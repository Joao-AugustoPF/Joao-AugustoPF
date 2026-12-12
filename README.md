# João Augusto Pupo Fagundes

Sou **desenvolvedor backend e full stack**. Trabalho com Node.js, TypeScript, NestJS, React e PostgreSQL.

Desenvolvo o [Envio Fácil Encomendas](https://enviofacilencomendas.com.br/), plataforma de logística com **mais de 500 usuários cadastrados** e **mais de 1.000 etiquetas emitidas por mês**. Implementei conectores para 10 transportadoras e a importação de pedidos de Shopify, Nuvemshop, Yampi, Tray e Bling.

[Portfólio](https://joaoaugustopf.com/) · [LinkedIn](https://www.linkedin.com/in/joaoaugustopf/) · [CV geral](https://joaoaugustopf.com/joao-augusto-cv.pdf) · [CV Backend](https://joaoaugustopf.com/joao-augusto-cv-backend.pdf) · [CV Full Stack](https://joaoaugustopf.com/joao-augusto-cv-full-stack.pdf)

## O que desenvolvi

- **Envio Fácil.** Para retomar a importação de pedidos após uma falha do Redis, fiz a API gravar os eventos dos webhooks no PostgreSQL antes de enviá-los à fila. Quando o serviço volta, uma rotina recupera os eventos pendentes.
- **[FLICAPP](https://flicapp.com.br/).** Fundei a plataforma e criei o painel em Next.js e o app em React Native. Integrei Google Calendar, WhatsApp Cloud API, Documenso, Mercado Pago e NFS-e Nacional. O assistente de IA que desenvolvi verifica permissões e pede confirmação antes de remarcar um atendimento.
- **BR BIT Sistemas.** Desenvolvi APIs REST em NestJS e telas em React para contratos, frequência e folha de pagamento no SAGEP Laboral DF. Contribuí para os testes E2E do fluxo financeiro. Em julho de 2026, a equipe registrou 1.000 execuções consecutivas com sucesso em Docker, sem novas tentativas. Também desenvolvi uma API em C#/.NET e um worker em Go com RabbitMQ para processar documentos fiscais.
- **Abrahão.** Criei um painel para excluir comandas e números de mesas em lote. Integrei o Bitrix24 ao Discord para avisar a equipe sobre mudanças de etapa e compartilhar os dados de entrada em operação de cada cliente.

## Código público

| Projeto | O que você pode conferir |
| --- | --- |
| [NFC Trace API](https://github.com/Joao-AugustoPF/nfc-trace-api) | API do meu TCC em NestJS e PostgreSQL. Os testes em Jest cobrem leituras repetidas, falhas de gravação e recuperação de eventos da outbox transacional. A validação com hardware NFC está pendente. |
| [Projeto de Ajuda](https://github.com/Joao-AugustoPF/projeto-de-ajuda) | MVP web e mobile que usa PostGIS e comunicação em tempo real para coordenar ajuda automotiva por localização. |
| [CS2 Coach](https://github.com/Joao-AugustoPF/cs2-coach) | Protótipo de análise de partidas com API NestJS, worker em Go, NATS JetStream e armazenamento S3/MinIO. |
| [Montador de Cubo Mágico](https://github.com/Joao-AugustoPF/rubiks-cube-solver-bot) | Leitura das faces, solução do cubo 3×3 e comunicação com ESP32. A validação mecânica ainda está pendente. |

Busco oportunidades de **backend ou full stack**, de preferência remotas ou híbridas. Curso Engenharia da Computação na SATC, com conclusão prevista para julho de 2027. Tenho inglês B2 pelo Michigan English Test.

<details>
<summary>English · Backend &amp; Full Stack Developer</summary>

## Backend & Full Stack Developer

I build REST APIs and web and mobile apps with Node.js, TypeScript, NestJS, React and PostgreSQL.

I develop [Envio Fácil Encomendas](https://enviofacilencomendas.com.br/), a logistics platform with **over 500 registered users** that issues **more than 1,000 shipping labels a month**. I built connectors for 10 carriers and order imports for Shopify, Nuvemshop, Yampi, Tray and Bling.

[Portfolio](https://joaoaugustopf.com/) · [LinkedIn](https://www.linkedin.com/in/joaoaugustopf/) · [General CV](https://joaoaugustopf.com/joao-augusto-cv-en.pdf) · [Backend CV](https://joaoaugustopf.com/joao-augusto-cv-backend-en.pdf) · [Full Stack CV](https://joaoaugustopf.com/joao-augusto-cv-full-stack-en.pdf)

## What I built

- **Envio Fácil.** To resume order imports after a Redis outage, I made the API store webhook events in PostgreSQL before queuing them. A recovery job picks up pending events once Redis is back online.
- **[FLICAPP](https://flicapp.com.br/).** I founded the platform and built its Next.js dashboard and React Native app. I integrated Google Calendar, WhatsApp Cloud API, Documenso, Mercado Pago and Brazil’s NFS-e invoicing system. The AI assistant I built checks permissions and asks for confirmation before rescheduling an appointment.
- **BR BIT Sistemas.** I built NestJS REST APIs and React screens for contracts, attendance and payroll in SAGEP Laboral DF. I contributed to end-to-end tests for the financial workflow. In July 2026, the team recorded 1,000 consecutive successful runs in Docker without retries. I also built a C#/.NET API and a Go worker that used RabbitMQ to process electronic invoices.
- **Abrahão.** I built a dashboard for deleting order tabs and table numbers in batches. I connected Bitrix24 to Discord to notify the team when a card changed stages and share each customer’s go-live details.

## Public code

| Project | What to explore |
| --- | --- |
| [NFC Trace API](https://github.com/Joao-AugustoPF/nfc-trace-api) | NestJS and PostgreSQL API for my undergraduate thesis. Jest tests cover duplicate scans, failed writes and recovery of transactional outbox events. NFC hardware validation is pending. |
| [Projeto de Ajuda](https://github.com/Joao-AugustoPF/projeto-de-ajuda) | Web and mobile MVP using PostGIS and real-time communication to coordinate roadside assistance by location. |
| [CS2 Coach](https://github.com/Joao-AugustoPF/cs2-coach) | Match analysis prototype with a NestJS API, a Go worker, NATS JetStream and S3/MinIO storage. |
| [Montador de Cubo Mágico](https://github.com/Joao-AugustoPF/rubiks-cube-solver-bot) | Face scanner, 3×3 cube solver and ESP32 communication interface. Mechanical validation is pending. |

I’m looking for a **backend or full-stack role**, preferably remote or hybrid. I’m studying Computer Engineering at SATC and expect to graduate in July 2027. I scored B2 on the Michigan English Test.

</details>
