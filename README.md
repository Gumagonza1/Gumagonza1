<div align="center">

# Gumaro González · @Gumagonza1

**Owner & CTO · Tacos Aragón** | Culiacán, Sinaloa, México

*Self-taught developer. I built the whole automation ecosystem of a real taco restaurant: 13 services in Docker on Google Cloud, taking real orders and real money every night.*

[![Portfolio](https://img.shields.io/badge/portfolio-gumaro.tacosaragon.com.mx-00e5ff?style=flat-square&logo=googlechrome&logoColor=black)](https://gumaro.tacosaragon.com.mx)
[![Website](https://img.shields.io/badge/tacosaragon.com.mx-live-00ff88?style=flat-square&logo=googlechrome&logoColor=black)](https://tacosaragon.com.mx)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Gumaro_González-0077B5?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/gumaro-antonio-gonz%C3%A1lez-arag%C3%B3n-57644b159)
[![Email](https://img.shields.io/badge/email-gumaro.gonzalez@tacosaragon.com.mx-a855f7?style=flat-square&logo=gmail&logoColor=white)](mailto:gumaro.gonzalez@tacosaragon.com.mx)

</div>

---

> ### 💳 CoDi payments with pey
>
> Customers pay **straight from their bank app** with [CoDi](https://www.banxico.org.mx/sistemas-de-pago/codi-cobro-digital-banco-me.html), Banxico's digital payment request: no account number to copy, no amount to type, no screenshot to send. The charge is sent through **[pey](https://pey.mx)**, and **the order only reaches the kitchen once pey confirms the payment**. If the bank request isn't accepted within 6 minutes, the customer gets a pey link to pay with CoDi or card.
>
> Built for **Hackatón México (November 2026)** and now live on the WhatsApp bot, the website and the delivery driver app.

---

## Featured project

### [aragon-bot](https://github.com/Gumagonza1/aragon-bot) · WhatsApp ordering bot

Takes orders in natural language (text, voice notes, photos, WhatsApp catalog carts) with **Gemini 3.8 Flash**. It computes the bill in code, charges delivery by **driving distance** (Google Routes API), registers every order in **Loyverse POS** and charges with **CoDi through pey**. It also tells the customer when the order will be ready based on the real kitchen load, remembers delivery spots for the driver, and keeps the WhatsApp catalog in sync with POS prices. Node.js 24 · whatsapp-web.js · SQLite · Docker.

---

## Stack

**Runtime & Backend**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)

**AI & Agents**

![Gemini](https://img.shields.io/badge/Gemini_3.8_Flash-ordering_bot_·_invoicing-4285F4?style=flat-square&logo=googlegemini&logoColor=white)
![Claude Code](https://img.shields.io/badge/Claude_Code-agents_·_CFO_·_PMO-000000?style=flat-square&logo=anthropic&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-public_server_·_tool_servers-a855f7?style=flat-square)

**Data & ML**

![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)
![LightGBM](https://img.shields.io/badge/LightGBM-forecasting-9ACD32?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

**Mobile**

![React Native](https://img.shields.io/badge/React_Native-61DAFB?style=flat-square&logo=react&logoColor=black)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)

**Infrastructure**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GCP](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![nginx](https://img.shields.io/badge/nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![Tailscale](https://img.shields.io/badge/Tailscale-000000?style=flat-square&logo=tailscale&logoColor=white)

**Integrations**

![CoDi · pey](https://img.shields.io/badge/CoDi-pey-00A86B?style=flat-square)
![WhatsApp](https://img.shields.io/badge/WhatsApp-25D366?style=flat-square&logo=whatsapp&logoColor=white)
![Loyverse](https://img.shields.io/badge/Loyverse_POS-FF6600?style=flat-square)
![Factura.com](https://img.shields.io/badge/Factura.com-CFDI_4.0-00b4a0?style=flat-square)
![SAT](https://img.shields.io/badge/SAT-CFDI_4.0-red?style=flat-square)
![Rappi · Uber Eats · DiDi Food](https://img.shields.io/badge/Rappi_·_Uber_Eats_·_DiDi_Food-delivery_apps-FF441F?style=flat-square)
![Mercado Pago](https://img.shields.io/badge/Mercado_Pago-00B1EA?style=flat-square&logo=mercadopago&logoColor=white)
![Google Maps](https://img.shields.io/badge/Google_Routes_API-4285F4?style=flat-square&logo=googlemaps&logoColor=white)
![Telegram](https://img.shields.io/badge/Telegram-26A5E4?style=flat-square&logo=telegram&logoColor=white)

---

## Aragón Ecosystem

A fully custom platform built from scratch to run a family restaurant: 13 services in Docker on a Google Cloud VM (plus Redis), handling orders, payments, deliveries, invoices and accounting every day.

```
Customer
  ├── WhatsApp ─────────────► aragon-bot              (Gemini · Loyverse · CoDi/pey)
  ├── Website ──────────────► tacos-aragon-web        (Flask · online orders · CFDI · CoDi)
  ├── AI assistants ────────► mcp-tacos-aragon        (public read-only MCP: menu, hours, order link)
  ├── Rappi / Uber / DiDi ──► tacos-api + uber/didi sessions (Playwright: prices, sold-out)
  └── Delivery tracking ────► tacos-aragon-entregas   (driver GPS · live tracking · cash on delivery)

                 ┌────────────────────────────────────────────────────┐
All of them ────►│ tacos-api  (central API)                           │
                 │ sales · kitchen display · CoDi via pey · CFDI      │
                 │ delivery-app sync · customer accounts              │
                 └───────────────┬────────────────────────────────────┘
                                 │
     ┌───────────────┬───────────┼─────────────┬──────────────────┐
     ▼               ▼           ▼             ▼                  ▼
 facturador      cfo-agent    pmo-agent     aragon-mlops   telegram-dispatcher
 (Telegram       (SAT · P&L   (Claude Code  (sales         (owner alerts
  invoicing,      · Claude)    fixes ·       forecast)       & commands)
  Gemini)                      health)
```

| Project | Stack | What it does |
|---|---|---|
| [aragon-bot](https://github.com/Gumagonza1/aragon-bot) | Node.js · Gemini · Loyverse · pey | WhatsApp ordering bot with AI, POS registration and CoDi payments |
| tacos-aragon-api | Node.js · Express · WebSocket · SQLite | Central API: sales, kitchen display, CoDi charges with pey, CFDI invoicing, Rappi / Uber Eats / DiDi Food sync |
| tacos-aragon-web | Python · Flask · Redis | Public website: menu, online ordering, CoDi checkout, self-service invoicing |
| tacos-aragon-entregas | Node.js · Express · WebSocket | Delivery service: driver GPS, routes, customer–driver chat, live tracking |
| tacos-aragon-facturador | Node.js · Gemini · Telegram | Invoicing bot: drafts the CFDI from a tax certificate, ticket photo or voice note; stamps only after a tap |
| cfo-aragon-agent | Python · FastAPI · Claude Code | AI CFO: bulk SAT CFDI download, P&L, taxes and inventory |
| pmo-agent | Node.js · Claude Code · MCP | Autonomous code and ops agent with a Docker health watcher |
| aragon-mlops | Python · DuckDB · LightGBM · Streamlit | Sales forecasting and executive dashboard on 5 years of tickets |
| mcp-tacos-aragon | Python · MCP | Public read-only MCP server so AI assistants can see the menu and build a WhatsApp order |
| tacos-aragon-app | React Native · Expo | Owner dashboard: sales, AI agent, CFO, deliveries, sold-out items |
| tacos-aragon-repartidor | React Native · Expo | Delivery driver app |
| Android apps | Android | Kitchen display, Rappi order alarm, and a tablet that poses as a Bluetooth printer to route delivery-app tickets to the kitchen printer |
| portfolio-aragon | Python · Flask | [gumaro.tacosaragon.com.mx](https://gumaro.tacosaragon.com.mx) |

Only aragon-bot is public; the rest are private because they hold the business's day-to-day operation.

---

## In production

- ✅ **CoDi payments with pey**: the order goes to the kitchen when the bank confirms (WhatsApp, website and driver app)
- ✅ WhatsApp bot taking real orders with Gemini, auto-registered in Loyverse POS
- ✅ Delivery charged by driving distance, live order tracking and a driver app
- ✅ Kitchen display with real-time load, used to quote prep times to customers
- ✅ Rappi, Uber Eats and DiDi Food kept in sync: prices and sold-out items
- ✅ CFDI 4.0 electronic invoicing (Factura.com), self-service on the website and by Telegram
- ✅ AI CFO for accounting, P&L and SAT analysis
- ✅ Sales forecasting with LightGBM and a daily forecast on Telegram
- ✅ Public MCP server so AI assistants can read the menu and hours
- ✅ Autonomous PMO agent that fixes recurring errors with Claude Code
- ✅ Monthly retention campaigns with personalized AI-generated promos, sent only after owner approval

---

## About

Restaurant owner and self-taught developer. I've built every tool myself, with no team, all in production and handling real money and real customers every day.

> *Building intelligent systems for the businesses that actually run Mexico.*

---
---

<div align="center"><b>Versión en Español</b></div>

---

> ### 💳 Cobro con CoDi a través de pey
>
> Los clientes pagan **directo desde la app de su banco** con [CoDi](https://www.banxico.org.mx/sistemas-de-pago/codi-cobro-digital-banco-me.html), el cobro digital de Banxico: sin copiar CLABE, sin escribir el monto, sin mandar captura. El cobro sale por **[pey](https://pey.mx)** y **el pedido entra a la cocina solo cuando pey confirma el pago**. Si el cliente no acepta la solicitud del banco en 6 minutos, le llega una liga de pey para pagar con CoDi o tarjeta.
>
> Hecho para el **Hackatón México (noviembre de 2026)** y ya funciona en el bot de WhatsApp, el sitio web y la app del repartidor.

## Proyecto destacado

### [aragon-bot](https://github.com/Gumagonza1/aragon-bot) · bot de pedidos por WhatsApp

Toma pedidos en lenguaje natural (texto, notas de voz, fotos y carritos del catálogo de WhatsApp) con **Gemini 3.8 Flash**. Arma la cuenta en código, cobra el envío por **kilómetros de ruta** (Google Routes API), registra cada orden en **Loyverse POS** y cobra con **CoDi a través de pey**. Además dice en cuánto estará el pedido según la carga real de la cocina, recuerda los lugares de entrega para el repartidor y mantiene el catálogo de WhatsApp con los precios del punto de venta. Node.js 24 · whatsapp-web.js · SQLite · Docker.

## Ecosistema Aragón

Plataforma construida desde cero para operar un restaurante familiar: 13 servicios en Docker en una VM de Google Cloud (más Redis), con pedidos, cobros, entregas, facturas y contabilidad todos los días.

| Proyecto | Stack | Qué hace |
|---|---|---|
| [aragon-bot](https://github.com/Gumagonza1/aragon-bot) | Node.js · Gemini · Loyverse · pey | Bot de pedidos por WhatsApp con IA, registro en el POS y cobro con CoDi |
| tacos-aragon-api | Node.js · Express · WebSocket · SQLite | API central: ventas, pantalla de cocina, cobros CoDi con pey, facturación CFDI, sincronización con Rappi / Uber Eats / DiDi Food |
| tacos-aragon-web | Python · Flask · Redis | Sitio web: carta, pedidos en línea, pago con CoDi, autofacturación |
| tacos-aragon-entregas | Node.js · Express · WebSocket | Servicio de entregas: GPS del repartidor, rutas, chat cliente–repartidor, rastreo en vivo |
| tacos-aragon-facturador | Node.js · Gemini · Telegram | Bot de facturación: arma el CFDI con la constancia, la foto del ticket o una nota de voz; timbra solo con un toque |
| cfo-aragon-agent | Python · FastAPI · Claude Code | CFO con IA: descarga masiva de CFDI del SAT, estado de resultados, impuestos e inventario |
| pmo-agent | Node.js · Claude Code · MCP | Agente autónomo de código y operación, con vigía de salud de Docker |
| aragon-mlops | Python · DuckDB · LightGBM · Streamlit | Pronóstico de ventas y tablero ejecutivo con 5 años de tickets |
| mcp-tacos-aragon | Python · MCP | Servidor MCP público de solo lectura: los asistentes de IA ven la carta y arman el pedido por WhatsApp |
| tacos-aragon-app | React Native · Expo | Tablero del dueño: ventas, agente IA, CFO, entregas, productos agotados |
| tacos-aragon-repartidor | React Native · Expo | App del repartidor |
| Apps Android | Android | Pantalla de cocina, alarma de pedidos de Rappi y una tablet que se hace pasar por impresora Bluetooth para mandar los tickets de las apps de reparto a la impresora de cocina |
| portfolio-aragon | Python · Flask | [gumaro.tacosaragon.com.mx](https://gumaro.tacosaragon.com.mx) |

Solo aragon-bot es público; los demás son privados porque llevan la operación diaria del negocio.

## En producción

- ✅ **Cobro con CoDi vía pey**: el pedido va a la cocina cuando el banco confirma (WhatsApp, sitio web y app del repartidor)
- ✅ Bot de WhatsApp tomando pedidos reales con Gemini, registrados solos en Loyverse POS
- ✅ Envío cobrado por kilómetros de ruta, rastreo del pedido en vivo y app del repartidor
- ✅ Pantalla de cocina con la carga en tiempo real, con la que se le dice al cliente en cuánto estará su pedido
- ✅ Rappi, Uber Eats y DiDi Food sincronizados: precios y productos agotados
- ✅ Facturación electrónica CFDI 4.0 (Factura.com), en el sitio web y por Telegram
- ✅ CFO con IA para contabilidad, estado de resultados y análisis del SAT
- ✅ Pronóstico de ventas con LightGBM y aviso diario por Telegram
- ✅ Servidor MCP público para que los asistentes de IA consulten la carta y el horario
- ✅ Agente PMO que corrige errores recurrentes con Claude Code
- ✅ Campañas mensuales de retención con promociones personalizadas por IA, que salen solo con la aprobación del dueño

## Contexto

Restaurantero y desarrollador autodidacta. Construí cada herramienta yo mismo, sin equipo, en producción real y con dinero y clientes reales todos los días.

> *Construyendo sistemas inteligentes para los negocios que realmente mueven México.*

---

<div align="center">
<sub>Culiacán, Sinaloa · Tacos Aragón · Mar–Dom 6 pm – 12:30 am</sub>
</div>
