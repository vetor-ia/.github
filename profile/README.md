# Vetor Inteligência Aplicada

**Inteligência aplicada para sistemas críticos dos setores público e privado.**

Desenvolvemos agentes de IA auditáveis, integrações baseadas em padrões abertos de interoperabilidade e engenharia de dados de alta confiabilidade — para que cada recomendação seja rastreável, explicável e submetida à decisão humana.

[Site institucional](https://vetor-ia.vercel.app) · Brasília, DF · Empresa Simples de Inovação (Inova Simples)

---

## Frentes de atuação

| Frente | Foco técnico |
|---|---|
| **Agentes de IA Auditáveis** | Automação documental e suporte operacional com citação obrigatória de evidências, rastreabilidade de decisão e fallback determinístico. |
| **Engenharia de Dados & Interoperabilidade** | Arquiteturas orientadas a padrões abertos (HL7 FHIR, APIs REST, modelagem semântica, terminologias e integração com sistemas legados). |
| **Inteligência Geoespacial & Monitoramento** | Cruzamento territorial, análise ambiental e salas de situação de alta densidade para tomada de decisão. |
| **Sistemas para Políticas Públicas** | Plataformas escaláveis com foco em transparência, governança de dados e conformidade regulatória. |

## Arquitetura operacional

```mermaid
flowchart LR
  A["01 · Fontes & Dados<br/>Bases públicas, sistemas legados,<br/>dados geoespaciais"] --> B["02 · Camada Semântica<br/>HL7 FHIR, APIs REST,<br/>terminologias e ontologias"]
  B --> C["03 · Agentes Auditáveis<br/>Citação de evidências,<br/>fallback determinístico"]
  C --> D["04 · Decisão Humana<br/>Revisão, validação e<br/>responsabilidade institucional"]
  A -. Trilha de auditoria append-only .-> D
```

## Princípios de governança

- **Auditabilidade nativa:** toda saída relevante preserva origem dos dados, regras aplicadas e histórico de decisões para revisão independente.
- **Supervisão humana obrigatória:** a pessoa responsável permanece no controle da decisão final, com registro explícito de justificativas em qualquer override.
- **Padrões abertos e portabilidade:** arquitetura sem aprisionamento proprietário, pronta para interoperar com bases oficiais e sistemas legados.
- **Privacidade e LGPD desde a concepção:** segregação estrita entre dados públicos agregados, ambientes sintéticos de demonstração e dados operacionais sensíveis.

---

**VETOR INTELIGENCIA APLICADA INOVA SIMPLES (I.S.)** · CNPJ `70.889.043/0001-55` · Brasília/DF
