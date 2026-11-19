# Açaí

**Triagem de alertas processuais por assunto, vínculo e prioridade.**

*Açaí* é o fruto que se separa, peneira e aproveita. O projeto faz o mesmo com a fila de alertas de um sistema de gestão jurídica: separa o que importa, peneira o que é repetido e entrega uma lista de trabalho.

> Vitrine do projeto. O código, a base de dados e os relatórios são privados. Esta página descreve o problema, a arquitetura e as decisões de projeto, sem expor dados, nomes, instituições, processos ou credenciais.

---

## O problema

Uma operação pericial recebe, todos os dias, alertas de andamento de centenas de processos. A fila acumulava milhares de cartões:

- o marcador de "importante" estava ligado na maior parte deles e, sozinho, não servia para priorizar;
- um cartão que chega hoje pode agrupar atos de dias ou meses anteriores;
- citar uma instituição no texto não prova que o assunto é dela;
- a equipe lia cartão a cartão, sem saber por onde começar.

A pergunta que o projeto responde: **o que, nesta fila, exige ação primeiro, e por quê.**

## A solução

Uma rotina local que lê os alertas pelas exportações oficiais do sistema e monta uma planilha e um painel com, para cada ato:

| Campo | O que traz |
|---|---|
| Assunto | Perícia e especialidade, recuperação judicial, falência ou outro |
| Vínculo | Instituição relacionada e o trecho que comprova o vínculo |
| Providência | O que o texto pede, para quem e o prazo expresso |
| Prioridade | Urgência sugerida, com a justificativa |
| Controle | Pendente, Em análise ou Concluído, marcado pela equipe |

## Como funciona

```
Exportações oficiais do sistema (alertas e históricos)
        │
        ▼
Separação por ato, com ID próprio
(data de chegada do cartão ≠ data do ato ≠ primeira coleta local)
        │
        ▼
Classificação: assunto, vínculo, providência, prioridade
        │
        ▼
Planilha filtrável + painel ──► revisão da equipe
```

## Decisões de projeto

1. **Somente leitura.** Nada é alterado, apagado ou marcado como lido no sistema de origem.
2. **Só pelos caminhos oficiais.** Os dados vêm das exportações da interface normal; integrações não homologadas pelo fornecedor ficaram de fora.
3. **Cada ato tem identidade.** O ID do andamento evita que conteúdo antigo reapareça como novidade.
4. **Vínculo exige evidência.** Mencionar uma instituição não basta para atribuir o assunto a ela.
5. **Prioridade aponta, não decide.** Prazos e providências duvidosos vão para revisão humana.

## Tecnologias

Python · Excel · painel HTML · testes automatizados

## Situação

| Parte | Situação |
|---|---|
| Análise da fila e testes de leitura | Concluídos |
| Carga do estoque de alertas e painel | Publicados (cerca de 9,5 mil alertas) |
| Coleta automática diária | Pendente de autorização |
| Medição da precisão da classificação | Pendente |

---

Desenvolvido por [Elias Alencar](https://github.com/alesncar).
