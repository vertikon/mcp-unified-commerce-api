# NATS Subjects Documentation

Este documento descreve todos os subjects NATS utilizados no MCP-HULK para comunicação entre serviços.

## Visão Geral

O MCP-HULK utiliza NATS JetStream para comunicação assíncrona entre componentes. Os subjects seguem o padrão hierárquico do NATS.

## Convenções de Nomenclatura

- **Formato:** `mcp-unified-commerce-api.<componente>.<ação>.<recurso>`
- **Exemplo:** `mcp-unified-commerce-api.state.update.mcp`
- **Wildcards:** `*` para qualquer palavra, `>` para qualquer sufixo

## Subjects por Componente

### State Management (B3)

#### Estado de MCPs
- `mcp-unified-commerce-api.state.mcp.create` - Criação de novo MCP
- `mcp-unified-commerce-api.state.mcp.update` - Atualização de MCP existente
- `mcp-unified-commerce-api.state.mcp.delete` - Exclusão de MCP
- `mcp-unified-commerce-api.state.mcp.snapshot` - Criação de snapshot de estado

#### Eventos de Estado
- `mcp-unified-commerce-api.state.events.>` - Todos os eventos de estado
- `mcp-unified-commerce-api.state.events.mcp` - Eventos relacionados a MCPs
- `mcp-unified-commerce-api.state.events.template` - Eventos relacionados a templates
- `mcp-unified-commerce-api.state.events.deployment` - Eventos relacionados a deployments

#### Cache
- `mcp-unified-commerce-api.state.cache.invalidate` - Invalidação de cache
- `mcp-unified-commerce-api.state.cache.update` - Atualização de cache

### MCP Protocol (B2)

#### Operações MCP
- `mcp-unified-commerce-api.mcp.generate` - Geração de projeto MCP
- `mcp-unified-commerce-api.mcp.validate` - Validação de projeto MCP
- `mcp-unified-commerce-api.mcp.deploy` - Deploy de projeto MCP
- `mcp-unified-commerce-api.mcp.status` - Status de operações MCP

#### Handlers
- `mcp-unified-commerce-api.mcp.handlers.>` - Todos os handlers MCP
- `mcp-unified-commerce-api.mcp.handlers.tools` - Handlers de tools
- `mcp-unified-commerce-api.mcp.handlers.resources` - Handlers de resources

### AI Layer (B6)

#### Operações de IA
- `mcp-unified-commerce-api.ai.chat` - Requisições de chat
- `mcp-unified-commerce-api.ai.rag` - Operações de RAG
- `mcp-unified-commerce-api.ai.memory` - Operações de memória
- `mcp-unified-commerce-api.ai.finetune` - Operações de fine-tuning

#### Modelos
- `mcp-unified-commerce-api.ai.models.>` - Operações com modelos
- `mcp-unified-commerce-api.ai.models.load` - Carregamento de modelo
- `mcp-unified-commerce-api.ai.models.unload` - Descarregamento de modelo

### Infrastructure (B7)

#### Mensageria
- `mcp-unified-commerce-api.infrastructure.messaging.>` - Mensagens de infraestrutura
- `mcp-unified-commerce-api.infrastructure.storage.>` - Operações de storage
- `mcp-unified-commerce-api.infrastructure.compute.>` - Operações de compute

### Services Layer (B15)

#### Orquestração
- `mcp-unified-commerce-api.services.orchestration.>` - Operações de orquestração
- `mcp-unified-commerce-api.services.workflows.>` - Workflows de serviços

### Monitoring (B14)

#### Métricas
- `mcp-unified-commerce-api.monitoring.metrics.>` - Publicação de métricas
- `mcp-unified-commerce-api.monitoring.alerts` - Alertas do sistema

#### Health Checks
- `mcp-unified-commerce-api.monitoring.health.>` - Health checks de componentes

## Padrões de Uso

### Request/Response
Para operações síncronas, use o padrão request/reply do NATS:
- **Request:** `mcp-unified-commerce-api.<componente>.<ação>`
- **Reply:** `_INBOX.<unique-id>`

### Pub/Sub
Para eventos assíncronos:
- **Publisher:** Publica em `mcp-unified-commerce-api.<componente>.<evento>`
- **Subscriber:** Subscreve em `mcp-unified-commerce-api.<componente>.<evento>` ou `mcp-unified-commerce-api.<componente>.>` para múltiplos eventos

### JetStream
Para garantia de entrega e persistência:
- **Stream:** `MCP_HULK_STREAM`
- **Consumer:** `mcp-unified-commerce-api-consumer-<componente>`

## Exemplos de Uso

### Publicar Evento de Criação de MCP
```go
nc.Publish("mcp-unified-commerce-api.state.mcp.create", data)
```

### Subscrever a Todos os Eventos de Estado
```go
nc.Subscribe("mcp-unified-commerce-api.state.events.>", handler)
```

### Request/Response para Validação
```go
msg, err := nc.Request("mcp-unified-commerce-api.mcp.validate", data, timeout)
```

## Segurança

- Todos os subjects são prefixados com `mcp-unified-commerce-api.` para evitar conflitos
- Use autenticação NATS para proteger os subjects
- Considere usar JetStream para operações críticas que requerem garantia de entrega

## Manutenção

Este documento deve ser atualizado sempre que novos subjects forem adicionados ao sistema.

**Última atualização:** 2025-11-18

