# Лабораторная работа №5. Развёртывание ELK, поиск, агрегации, ILM и мониторинг

Для запуска всего стенда (Elasticsearch, Kibana, Elasticsearch Exporter, Prometheus, Grafana):

```bash
docker compose up -d
```

Адреса компонентов после запуска:

| Компонент | Адрес |
|---|---|
| Elasticsearch API | http://localhost:9200 |
| Kibana | http://localhost:5601 |
| Elasticsearch Exporter | http://localhost:9114/metrics |
| Prometheus | http://localhost:9090 |
| Grafana (admin / admin) | http://localhost:3000 |

## 1. Развёртывание ELK и состояние кластера

Кластер поднят в одноузловой конфигурации (`discovery.type=single-node`, `xpack.security.enabled=false`) через `docker-compose.yml`. Проверка состояния кластера выполнялась в **Kibana → Dev Tools**:

```json
GET _cluster/health
```

![Статус кластера](fig/cluster_health.png)

### Ответы на контрольные вопросы по статусу кластера

- **Какой статус у кластера и почему он такой на одном узле:** на пустом одноузловом кластере без пользовательских индексов статус `green` (активны только системные шарды с `number_of_replicas: 0`). Однако при создании любого индекса с настройками по умолчанию (`1 primary` и `1 replica`) статус кластера меняется на `yellow`. В Elasticsearch действует правило: primary-шард и его replica-шард никогда не размещаются на одной ноде, чтобы при отказе сервера копия данных уцелела на другом узле. На единственной ноде primary-шард успешно назначается, а реплика остаётся в состоянии `UNASSIGNED`.
- **Что нужно, чтобы статус стал `green`:** для локального одноузлового стенда необходимо отключить реплики (`"number_of_replicas": 0` в настройках индекса или шаблона `index_template`). В продакшене для обеспечения отказоустойчивости в кластер добавляется вторая data-нода, куда Elasticsearch автоматически перенесёт неназначенные реплики.

## 2. Данные, маппинг индекса, поиск и агрегации

### Создание индекса с явным маппингом

Для хранения логов создан индекс `app-logs` с объявлением типов полей (после создания установлено `"number_of_replicas": 0`):

```json
PUT /app-logs
{
  "mappings": {
    "properties": {
      "timestamp": { "type": "date" },
      "level":     { "type": "keyword" },
      "service":   { "type": "keyword" },
      "message":   { "type": "text" },
      "trace_id":  { "type": "keyword" }
    }
  }
}

PUT /app-logs/_settings
{
  "index": {
    "number_of_replicas": 0
  }
}
```

Тип `keyword` выбран для полей точного совпадения, фильтрации и агрегаций (`level`, `service`, `trace_id`), а `text` — для полнотекстового поиска с токенизацией по тексту сообщения (`message`).

### Загрузка тестовых логов

Через `_bulk` API в индекс `app-logs` загружены синтетические записи логов микросервисов (`api-gateway`, `auth-service`, `order-service`, `payment-service`) с разными уровнями (`INFO`, `WARN`, `ERROR`) и сквозными `trace_id`:

```json
POST /app-logs/_bulk
{"index":{}}
{"timestamp":"2026-12-07T14:00:05Z","level":"INFO","service":"api-gateway","message":"Incoming POST /api/v1/login request from 192.168.1.14","trace_id":"tr-1001a"}
...
```

### Поисковые запросы и агрегации

**1. Полнотекстовый поиск по `message`:**

```json
GET /app-logs/_search
{
  "query": {
    "match": {
      "message": "timeout"
    }
  }
}
```

![Полнотекстовый поиск по message](fig/search_fulltext.png)

**2. Фильтр по `level = ERROR` и временному диапазону:**

```json
GET /app-logs/_search
{
  "query": {
    "bool": {
      "filter": [
        { "term": { "level": "ERROR" } },
        {
          "range": {
            "timestamp": {
              "gte": "2026-12-07T14:00:00Z",
              "lte": "2026-12-07T14:15:00Z"
            }
          }
        }
      ]
    }
  }
}
```

![Фильтр по ERROR и времени](fig/search_filter_error_time.png)

**3. Поиск цепочки событий по конкретному `trace_id`:**

```json
GET /app-logs/_search
{
  "sort": [{ "timestamp": "asc" }],
  "query": {
    "term": {
      "trace_id": "tr-7741a"
    }
  }
}
```

![Поиск по trace_id](fig/search_trace_id.png)

**4. Агрегация количества логов по `level` и `service`:**

```json
GET /app-logs/_search
{
  "size": 0,
  "aggs": {
    "by_level": { "terms": { "field": "level" } },
    "by_service": { "terms": { "field": "service" } }
  }
}
```

![Агрегация по level и service](fig/aggs_level_service.png)

### Визуализация в Kibana

В Kibana создан Data View `app-logs*` (поле времени `timestamp`), после чего в **Analytics → Visualize Library → Lens** построена столбчатая диаграмма распределения записей по уровням логирования (`INFO`, `WARN`, `ERROR`):

![Визуализация по level в Kibana Lens](fig/kibana_visualization.png)

## 3. Автоматическая ротация индексов (ILM + rollover)

Для демонстрации автоматической ротации без ожидания стандартных 10 минут интервал проверки ILM уменьшен до 5 секунд:

```json
PUT _cluster/settings
{
  "transient": {
    "indices.lifecycle.poll_interval": "5s"
  }
}
```

### ILM-политика и шаблон индекса

Создана политика `app-logs-policy` с переходом в новый индекс при достижении `max_size: 5mb`, `max_age: 1d` или `max_docs: 5` (для наглядной демонстрации) и удалением старых индексов через 7 дней:

```json
PUT _ilm/policy/app-logs-policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_size": "5mb",
            "max_age": "1d",
            "max_docs": 5
          }
        }
      },
      "delete": {
        "min_age": "7d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

Политика и write-алиас `app-logs-alias` привязаны к шаблону `app-logs-template` для всех индексов по маске `app-logs-stream-*`:

```json
PUT _index_template/app-logs-template
{
  "index_patterns": ["app-logs-stream-*"],
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 0,
      "index.lifecycle.name": "app-logs-policy",
      "index.lifecycle.rollover_alias": "app-logs-alias"
    },
    "mappings": {
      "properties": {
        "timestamp": { "type": "date" },
        "level":     { "type": "keyword" },
        "service":   { "type": "keyword" },
        "message":   { "type": "text" },
        "trace_id":  { "type": "keyword" }
      }
    }
  }
}
```

### Проверка срабатывания rollover

Создан начальный индекс `app-logs-stream-000001` с `"is_write_index": true` для алиаса `app-logs-alias`, после чего в алиас отправлено 6 документов через `POST /app-logs-alias/_bulk?refresh=true`. Запись через alias позволяет прозрачно переключать поток данных на новый индекс во время rollover без изменения настроек и перезапуска приложений.

Проверка списка индексов после срабатывания rollover:

```json
GET _cat/indices/app-logs-stream-*?v&s=index
```

В списке появился новый пустой индекс `app-logs-stream-000002`, на который автоматически переключился флаг записи:

![Список индексов после rollover](fig/ilm_rollover_indices.png)

## 4. Мониторинг кластера

Поскольку Elasticsearch отдаёт статистику в собственном JSON-формате, для сбора метрик в Prometheus развёрнут `elasticsearch-exporter` (`:9114`), настроено скрапирование в `prometheus.yml` (раз в 5 секунд), а в Grafana собран дашборд с тремя ключевыми панелями:

1. **Cluster Health Status** (`elasticsearch_cluster_health_status`) — текущее состояние кластера (`green = 1`, `yellow = 0`, `red = 0`).
2. **JVM Heap Usage (%)** (`(elasticsearch_jvm_memory_used_bytes{area="heap"} / elasticsearch_jvm_memory_max_bytes{area="heap"}) * 100`) — процент заполнения кучи JVM и циклы сборки мусора.
3. **Indexing & Search Rate** (`sum(rate(elasticsearch_indices_indexing_index_total[1m]))` и `sum(rate(elasticsearch_indices_search_query_total[1m]))`) — скорость индексации документов и поисковых запросов в секунду.

![Дашборд мониторинга Elasticsearch в Grafana](fig/grafana_dashboard.png)

Отдельные панели:

![Статус кластера](fig/grafana_cluster_status.png)
![Использование JVM Heap](fig/grafana_jvm_heap.png)
![Скорость индексации и поиска](fig/grafana_indexing_search_rate.png)

### Обоснование трёх метрик для алертов

| Метрика и условие алерта | Что ловит | Чем грозит |
|---|---|---|
| **`elasticsearch_cluster_health_status{color="red"} == 1`** (или `color="yellow"` для многоузлового кластера) | Потерю одного или нескольких primary-шардов (`red`) либо неназначенные реплики (`yellow`) при падении ноды или сбое диска | Частичной или полной недоступностью данных на чтение и запись; при выходе из строя единственной оставшейся реплики происходит безвозвратная потеря логов |
| **`elasticsearch_jvm_memory_used_bytes{area="heap"} / elasticsearch_jvm_memory_max_bytes{area="heap"} > 0.85`** (дольше 5 минут) | Критическое заполнение памяти JVM (тяжёлые агрегации, избыток шардов на ноду, утечка памяти) | Длительными паузами Stop-the-World сборщика мусора, выпадением узла из кластера по таймауту и падением процесса с `OutOfMemoryError` |
| **`elasticsearch_filesystem_data_available_bytes / elasticsearch_filesystem_data_size_bytes < 0.15`** (менее 15% свободного места) | Исчерпание дискового пространства под шарды при резком всплеске логов или сбое ILM-политики удаления | Достижением порога `flood_stage` watermark (95% заполнения диска): Elasticsearch автоматически переведёт все индексы в режим `read_only_allow_delete`, и приём новых логов полностью остановится |

## Итог

Развёрнут локальный стек Elasticsearch и Kibana, создан индекс `app-logs` с явным маппингом, загружены тестовые логи и отработаны полнотекстовый поиск, фильтрация по уровню/времени, трассировка по `trace_id`, агрегации и визуализация в Lens. Настроена автоматическая ротация индексов через ILM и write-alias с подтверждением создания нового индекса после rollover, а также подключён мониторинг кластера через `elasticsearch-exporter`, Prometheus и Grafana.
# Лабораторная работа №5. Развёртывание ELK, поиск, агрегации, ILM и мониторинг

Для запуска всего стенда (Elasticsearch, Kibana, Elasticsearch Exporter, Prometheus, Grafana):

```bash
docker compose up -d
```

Адреса компонентов после запуска:

| Компонент | Адрес |
|---|---|
| Elasticsearch API | http://localhost:9200 |
| Kibana | http://localhost:5601 |
| Elasticsearch Exporter | http://localhost:9114/metrics |
| Prometheus | http://localhost:9090 |
| Grafana (admin / admin) | http://localhost:3000 |

## 1. Развёртывание ELK и состояние кластера

Кластер поднят в одноузловой конфигурации (`discovery.type=single-node`, `xpack.security.enabled=false`) через `docker-compose.yml`. Проверка состояния кластера выполнялась в **Kibana → Dev Tools**:

```json
GET _cluster/health
```

![Статус кластера](fig/cluster_health.png)

### Ответы на контрольные вопросы по статусу кластера

- **Какой статус у кластера и почему он такой на одном узле:** на пустом одноузловом кластере без пользовательских индексов статус `green` (активны только системные шарды с `number_of_replicas: 0`). Однако при создании любого индекса с настройками по умолчанию (`1 primary` и `1 replica`) статус кластера меняется на `yellow`. В Elasticsearch действует правило: primary-шард и его replica-шард никогда не размещаются на одной ноде, чтобы при отказе сервера копия данных уцелела на другом узле. На единственной ноде primary-шард успешно назначается, а реплика остаётся в состоянии `UNASSIGNED`.
- **Что нужно, чтобы статус стал `green`:** для локального одноузлового стенда необходимо отключить реплики (`"number_of_replicas": 0` в настройках индекса или шаблона `index_template`). В продакшене для обеспечения отказоустойчивости в кластер добавляется вторая data-нода, куда Elasticsearch автоматически перенесёт неназначенные реплики.

## 2. Данные, маппинг индекса, поиск и агрегации

### Создание индекса с явным маппингом

Для хранения логов создан индекс `app-logs` с объявлением типов полей (после создания установлено `"number_of_replicas": 0`):

```json
PUT /app-logs
{
  "mappings": {
    "properties": {
      "timestamp": { "type": "date" },
      "level":     { "type": "keyword" },
      "service":   { "type": "keyword" },
      "message":   { "type": "text" },
      "trace_id":  { "type": "keyword" }
    }
  }
}

PUT /app-logs/_settings
{
  "index": {
    "number_of_replicas": 0
  }
}
```

Тип `keyword` выбран для полей точного совпадения, фильтрации и агрегаций (`level`, `service`, `trace_id`), а `text` — для полнотекстового поиска с токенизацией по тексту сообщения (`message`).

### Загрузка тестовых логов

Через `_bulk` API в индекс `app-logs` загружены синтетические записи логов микросервисов (`api-gateway`, `auth-service`, `order-service`, `payment-service`) с разными уровнями (`INFO`, `WARN`, `ERROR`) и сквозными `trace_id`:

```json
POST /app-logs/_bulk
{"index":{}}
{"timestamp":"2026-12-07T14:00:05Z","level":"INFO","service":"api-gateway","message":"Incoming POST /api/v1/login request from 192.168.1.14","trace_id":"tr-1001a"}
...
```

### Поисковые запросы и агрегации

**1. Полнотекстовый поиск по `message`:**

```json
GET /app-logs/_search
{
  "query": {
    "match": {
      "message": "timeout"
    }
  }
}
```

![Полнотекстовый поиск по message](fig/search_fulltext.jpg)

**2. Фильтр по `level = ERROR` и временному диапазону:**

```json
GET /app-logs/_search
{
  "query": {
    "bool": {
      "filter": [
        { "term": { "level": "ERROR" } },
        {
          "range": {
            "timestamp": {
              "gte": "2026-12-07T14:00:00Z",
              "lte": "2026-12-07T14:15:00Z"
            }
          }
        }
      ]
    }
  }
}
```

![Фильтр по ERROR и времени](fig/search_filter_error_time.jpg)

**3. Поиск цепочки событий по конкретному `trace_id`:**

```json
GET /app-logs/_search
{
  "sort": [{ "timestamp": "asc" }],
  "query": {
    "term": {
      "trace_id": "tr-7741a"
    }
  }
}
```

![Поиск по trace_id](fig/search_trace_id.jpg)

**4. Агрегация количества логов по `level` и `service`:**

```json
GET /app-logs/_search
{
  "size": 0,
  "aggs": {
    "by_level": { "terms": { "field": "level" } },
    "by_service": { "terms": { "field": "service" } }
  }
}
```

![Агрегация по level и service](fig/aggs_level_service.jpg)

### Визуализация в Kibana

В Kibana создан Data View `app-logs*` (поле времени `timestamp`), после чего в **Analytics → Visualize Library → Lens** построена столбчатая диаграмма распределения записей по уровням логирования (`INFO`, `WARN`, `ERROR`):

![Визуализация по level в Kibana Lens](fig/kibana_visualization.png)

## 3. Автоматическая ротация индексов (ILM + rollover)

Для демонстрации автоматической ротации без ожидания стандартных 10 минут интервал проверки ILM уменьшен до 5 секунд:

```json
PUT _cluster/settings
{
  "transient": {
    "indices.lifecycle.poll_interval": "5s"
  }
}
```

### ILM-политика и шаблон индекса

Создана политика `app-logs-policy` с переходом в новый индекс при достижении `max_size: 5mb`, `max_age: 1d` или `max_docs: 5` (для наглядной демонстрации) и удалением старых индексов через 7 дней:

```json
PUT _ilm/policy/app-logs-policy
{
  "policy": {
    "phases": {
      "hot": {
        "actions": {
          "rollover": {
            "max_size": "5mb",
            "max_age": "1d",
            "max_docs": 5
          }
        }
      },
      "delete": {
        "min_age": "7d",
        "actions": {
          "delete": {}
        }
      }
    }
  }
}
```

Политика и write-алиас `app-logs-alias` привязаны к шаблону `app-logs-template` для всех индексов по маске `app-logs-stream-*`:

```json
PUT _index_template/app-logs-template
{
  "index_patterns": ["app-logs-stream-*"],
  "template": {
    "settings": {
      "number_of_shards": 1,
      "number_of_replicas": 0,
      "index.lifecycle.name": "app-logs-policy",
      "index.lifecycle.rollover_alias": "app-logs-alias"
    },
    "mappings": {
      "properties": {
        "timestamp": { "type": "date" },
        "level":     { "type": "keyword" },
        "service":   { "type": "keyword" },
        "message":   { "type": "text" },
        "trace_id":  { "type": "keyword" }
      }
    }
  }
}
```

### Проверка срабатывания rollover

Создан начальный индекс `app-logs-stream-000001` с `"is_write_index": true` для алиаса `app-logs-alias`, после чего в алиас отправлено 6 документов через `POST /app-logs-alias/_bulk?refresh=true`. Запись через alias позволяет прозрачно переключать поток данных на новый индекс во время rollover без изменения настроек и перезапуска приложений.

Проверка списка индексов после срабатывания rollover:

```json
GET _cat/indices/app-logs-stream-*?v&s=index
```

В списке появился новый пустой индекс `app-logs-stream-000002`, на который автоматически переключился флаг записи:

![Список индексов после rollover](fig/ilm_rollover_indices_2.png)

## 4. Мониторинг кластера

Поскольку Elasticsearch отдаёт статистику в собственном JSON-формате, для сбора метрик в Prometheus развёрнут `elasticsearch-exporter` (`:9114`), настроено скрапирование в `prometheus.yml` (раз в 5 секунд), а в Grafana собран дашборд с тремя ключевыми панелями:

1. **Cluster Health Status** (`elasticsearch_cluster_health_status`) — текущее состояние кластера (`green = 1`, `yellow = 0`, `red = 0`).
2. **JVM Heap Usage (%)** (`(elasticsearch_jvm_memory_used_bytes{area="heap"} / elasticsearch_jvm_memory_max_bytes{area="heap"}) * 100`) — процент заполнения кучи JVM и циклы сборки мусора.
3. **Indexing & Search Rate** (`sum(rate(elasticsearch_indices_indexing_index_total[1m]))` и `sum(rate(elasticsearch_indices_search_query_total[1m]))`) — скорость индексации документов и поисковых запросов в секунду.

![Дашборд мониторинга Elasticsearch в Grafana](fig/grafana_dashboard.png)

Отдельные панели:

![Статус кластера](fig/grafana_cluster_status_2.png)
![Использование JVM Heap](fig/grafana_jvm_heap_2.png)
![Скорость индексации и поиска](fig/grafana_indexing_search_rate_2.png)

### Обоснование трёх метрик для алертов

| Метрика и условие алерта | Что ловит | Чем грозит |
|---|---|---|
| **`elasticsearch_cluster_health_status{color="red"} == 1`** (или `color="yellow"` для многоузлового кластера) | Потерю одного или нескольких primary-шардов (`red`) либо неназначенные реплики (`yellow`) при падении ноды или сбое диска | Частичной или полной недоступностью данных на чтение и запись; при выходе из строя единственной оставшейся реплики происходит безвозвратная потеря логов |
| **`elasticsearch_jvm_memory_used_bytes{area="heap"} / elasticsearch_jvm_memory_max_bytes{area="heap"} > 0.85`** (дольше 5 минут) | Критическое заполнение памяти JVM (тяжёлые агрегации, избыток шардов на ноду, утечка памяти) | Длительными паузами Stop-the-World сборщика мусора, выпадением узла из кластера по таймауту и падением процесса с `OutOfMemoryError` |
| **`elasticsearch_filesystem_data_available_bytes / elasticsearch_filesystem_data_size_bytes < 0.15`** (менее 15% свободного места) | Исчерпание дискового пространства под шарды при резком всплеске логов или сбое ILM-политики удаления | Достижением порога `flood_stage` watermark (95% заполнения диска): Elasticsearch автоматически переведёт все индексы в режим `read_only_allow_delete`, и приём новых логов полностью остановится |

## Итог

Развёрнут локальный стек Elasticsearch и Kibana, создан индекс `app-logs` с явным маппингом, загружены тестовые логи и отработаны полнотекстовый поиск, фильтрация по уровню/времени, трассировка по `trace_id`, агрегации и визуализация в Lens. Настроена автоматическая ротация индексов через ILM и write-alias с подтверждением создания нового индекса после rollover, а также подключён мониторинг кластера через `elasticsearch-exporter`, Prometheus и Grafana.
Лабороторная, показалась достаточно лёгкой, пересмотрел лекцию, пообщался с AI и за пару часов сделал. Даже особо сказать негочего, только если на послденем этапе графики не отображались, почемут-то, я реквесты отправил чере эластик и графики и появились наглядные графики 
