# Gabriel Januário

**Citizen Developer · PPCP e Operações Industriais · Automação e Dados para o chão de fábrica**

Sou da indústria metalmecânica há mais de 13 anos, do chão de fábrica ao Planejamento, Programação e Controle da Produção (PPCP). Conheço o problema por dentro, então construo as ferramentas que a operação precisa: transformo dados de apontamento e de ERP em indicadores, automações e aplicações que apoiam decisões de capacidade, sequenciamento e prazo.

Trabalho como citizen developer: parto da regra de negócio, valido cada número com a operação e uso ferramentas de dados, low-code e IA generativa para entregar rápido e com qualidade.

[LinkedIn](https://linkedin.com/in/gabriel-janu%C3%A1rio1) · [Case PULSO](https://github.com/gabriel-januario/pulso) · [Demonstração interativa](https://gabriel-januario.github.io/pulso/)

## O que eu faço

- **Traduzo o processo em regra.** Defino como cada indicador é calculado (dia produtivo, capacidade, perdas, hora extra) antes de construir qualquer tela.
- **Transformo dados operacionais em decisão.** Concilio programação e execução, organizo a base e entrego painéis que respondem a perguntas da gestão.
- **Automatizo o que é repetitivo.** Substituo horas de planilha a cada fechamento por cálculo automático, relatórios em PDF e planilhas com fórmulas auditáveis.
- **Garanto que o número está certo.** Documento as fórmulas, trato as exceções e valido os resultados com testes antes de publicar.

## Projeto em destaque · PULSO

Sistema de análise de desempenho da usinagem, criado para responder a uma pergunta de PPCP: **qual grupo de máquinas investigar antes da próxima reunião de carga?**

O PULSO cruza apontamentos de produção, calendário fabril e escalas para calcular capacidade, utilização e perdas, do indicador consolidado até o apontamento de cada máquina. Nasceu como uma ferramenta de uso diário e evoluiu para uma aplicação web com motor de cálculo testado.

| Etapa | Como resolvi |
|---|---|
| Problema | A pergunta "quanto da capacidade estamos usando?" exigia horas de planilha a cada fechamento. |
| Regras de negócio | Dia produtivo de 06h às 06h; capacidade a partir dos turnos validados; apontamentos simultâneos contam uma vez; hora extra fora da utilização; parada de manutenção até o retorno da máquina. |
| Solução | 16 telas (visão geral, painel BI, manutenção, perdas, carteira e prazos, simulador, qualidade dos dados, horas extras, calendário fabril), relatórios em PDF e Excel. |
| Qualidade | 86 testes automatizados; a migração da versão de uso diário para a aplicação web foi validada número a número. |
| Dados | Base de demonstração transformada, sem identificar empresa, máquinas ou pessoas. |

[Roteiro da demonstração](https://github.com/gabriel-januario/pulso#roteiro-de-demonstra%C3%A7%C3%A3o) · [Regras de negócio](https://github.com/gabriel-januario/pulso/blob/main/docs/REGRAS-DE-NEGOCIO.md) · [Decisões de arquitetura](https://github.com/gabriel-januario/pulso/blob/main/docs/ARQUITETURA.md)

## Entregas na indústria

- **Controle da produção digital.** Implantei um controle para rastrear o programado e o realizado. O processo foi aprovado pelo Sistema de Gestão da Qualidade (SGQ).
- **Conciliação de dados e indicadores.** Cruzei a programação com os apontamentos do ERP Senior e desenvolvi indicadores de carga, capacidade e aderência à programação para análise de desvios com as áreas operacionais.

## Como uso IA

Uso IA generativa como apoio à programação, à refatoração e à escrita de testes. O problema, as regras de negócio e a validação dos resultados são meus: eu decido *o que* precisa ser verdade, a IA acelera o *como* e os testes garantem que o resultado continua correto.

## Ferramentas

| Área | Ferramentas |
|---|---|
| Dados e indicadores | Excel, SQL, Power BI |
| Desenvolvimento com apoio de IA | React, TypeScript e SQLite (no PULSO) · Python (em estudo) |
| ERP e planejamento | ERP Senior, SAP, Protheus, Dynamics 365, Spider Project, Microsoft Project, vivência com APS/MES |
| Métodos | Scrum (PSM I), mapeamento de processos, melhoria contínua |

## Formação e certificação

- Tecnólogo em Gestão da Produção Industrial · FATEC Sertãozinho
- Professional Scrum Master I (PSM I)
