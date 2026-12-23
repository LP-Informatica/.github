# 👋 Hola, soy Leonardo Pedroza

### Arquitecto Principal & CTO Fraccional · Medios de Pago, Fintech & Cloud
**Fundador de Plataformas Fintech & Cloud · ~40 años en Banca, Medios de Pago, BI y Cloud AWS**

🌐 **Portafolio Web Interactivo (ES/EN · CV / PDF):** **[https://leonardo-pedroza.github.io](https://leonardo-pedroza.github.io)**

**ISO 8583 · EMV 100% Full Grade · PCI DSS 4.0 · AWS Payment Cryptography (HSM) · IBM i / AS400 → Cloud · Business Intelligence · IA Generativa**

**Arquitecto Principal, CTO Fraccional y Fundador de Plataformas Fintech & Cloud** con trayectoria continua desde **1986** en banca universal, seguros, *Business Intelligence* y medios de pago de alta criticidad. Diseño y entrego plataformas financieras de punta a punta: desde motores de autorización en tiempo real **ISO 8583 / EMV Full Grade** integrados con **AWS Payment Cryptography (HSM)** y migraciones de switches legados (**IBM i / AS400, Postilion, IST**), hasta **ONMIPAY**, pipelines de **Clearing & Settlement Multi-Moneda (Mastercard IPM)**, plataformas B2B/verticales cloud y consolas operativas potenciadas con **Agentes de IA PCI-safe**.

> **Diferenciador clave:** Dominio práctico de ambos mundos — *Legacy Bancario* (`IBM i/AS400`, `RPG ILE`, `COBOL/DB2`, `Postilion`, `IST 7.7`, `Adapty`, `DataStage`, `ESSBASE/OLAP`) y *Cloud-Native Payments & AI* (`AWS`, `TypeScript`, `Node 22`, `EMV Full Grade`, `FPE AES-FF1`, `DUKPT`, `Agentes IA`) — ideal para liderar modernizaciones financieras sin riesgo operativo.

---

## 🏛️ Ecosistema de Proyectos Arquitectados *(Repositorios Privados bajo NDA / PCI DSS)*

| # | Sistema | Dominio | Arquitectura & Logros Clave |
| :-: | :--- | :--- | :--- |
| **1** | **★ ONMIPAY — Plataforma OMF & OnmiFiscal (`onmipay-plataforma`)** | Pagos B2B, Facturación & Payouts | **Plato fuerte del ecosistema:** Monorepo enterprise conectado a **NextPos Cloud** (`Visa/Mastercard/R4`) con dos núcleos **NestJS** y BDs segregadas (`dbmate`): **OMF** (`omf_api`: `MerchantPay` + POS/TMS, `OnmiBoard`, `OnmiPayout`) y **OnmiFiscal** (`fiscal_api`: Facturación Digital SENIAT `CCFHD`). Incluye Consola `React+Vite` (Backoffice + NOC por rol), `Checkout` en **Next.js** (**Lighthouse 99 · CLS 0**), identidad compatible **AWS Cognito**, `OpenAPI` canónico, **`sdk_ts`** para verticales, **HAProxy**, **Terraform** (AWS multi-cuenta OIDC) y **+540 pruebas automatizadas** con 9 checks CI (**Gitleaks**, `npm audit signatures` y **Lighthouse**). |
| **2** | **Issuer ISO 8583 Authorization Engine** | Pagos en Tiempo Real | Motor H2H TCP + BullMQ/Redis (`TypeScript/Node.js`). **EMV 100% Full Grade** (`DE55` binario 999B, `ARQC/ARPC Tag 91` en AWS Payment Cryptography, Multi-CVN `10/14/18`, Tag `57` BCD, `CID/ATC` anti-replay, `Issuer Scripts 71/72`), `PIN Online`, `dCVV2` dinámico, `3DS 2.2`, `PreAuth/Incremental/Completion`, `MoneySend`, `CoF/MDES` y Tokenización PAN Único PCI DSS 4.0. |
| **3** | **Clearing & Settlement Batch Engine** | Clearing & Contabilidad | Ingesta binaria **Mastercard IPM** (`1014+RDW`, `T112/T120/T114/T057`), preservación `DE55` BER-TLV y reconciliación `DF31/9F5B`. Pipeline completo **N0 Pre-conciliación → N1 Auth vs. Clearing → N2 Posteo/Vencimientos → N3 Liquidación Multi-ICA / Multi-Moneda** con trazabilidad FX y suite automatizada Jest. |
| **4** | **Banking Core Config API & AI Agent** | Gobierno, IAM & IA | API REST maestra (+80 módulos) en `Node.js/Express/PostgreSQL 16+`, autenticación JWT, RBAC granular, **Control Dual**, bitácora inmutable y **Agente IA Operativo (Tool-Use / SSE)** 100% PCI-safe (solo metadatos, cero acceso a PANs). |
| **5** | **Digital Brain & Real-Time ISO Monitor** | Consola Operativa | Suite `React + MUI` con 7 verticales de parametría (+110 pantallas), **Mission Control**, **Monitor ISO en vivo** con inspección DE por DE y popout multi-monitor, **Control Center** de sockets/workers/red `0800` y gestión EMV Full Grade. |
| **6** | **Multi-Domain Banking Requests Monorepo** | Emisión B2B & Originación | Monorepo DDD (`TypeScript 5.9 · Node 22 · React/Vite · Tailwind · PostgreSQL · Docker`) en 4 dominios independientes (**Emisión Asistida B2B, Tarjetas, Afiliación de Comercios y POS**), diseñador visual de plásticos, tarifarios con vigencias versionadas, workers de SLA y webhooks. |
| **7** | **Tarima v2 — OTT Streaming & Live Events (`tarima-v2`)** | Video Cloud, Flutter & Monetización | Monorepo multi-plataforma (**Next.js** vitrina/taquilla/cursos, **Flutter** Android/iOS/Web, reproductor **Video 360° con subtítulos `.vtt` sobre esfera**, **React** admin/portal de socios y **NestJS** API) con clientes **OpenAPI** autogenerados (`TypeScript + Dart`, validados en `contract.e2e-spec.ts`) y *Tarima UI System* compartido. **PostgreSQL 16 (57 tablas en 10 esquemas + RLS + `dbmate`)**, **Redis 7**, **Firebase**, `PaymentGateway` por tienda/país, pipeline AWS Media/Multi-CDN y cobros/facturación SENIAT/reparto (*split*) sobre **ONMIPAY**. |
| **8** | **Portal Cautivo Wi-Fi Comercial (`LPPortalCautivo`)** | Networking, Pagos & CRM | Solución comercial Hotspot integrada con **MikroTik (hAP ax³)** (`Node.js 22/24`, `Express`, `node:sqlite WAL`). Cobro de planes en USD/Bs por **Pago Móvil** con **tasa oficial BCV automática**, aprobación en tiempo real vía **Bot de Telegram** o panel admin, tokens con corte automático en router, cortesías controladas por MAC, arquitectura **Multi-Sitio/Multi-Zona** con galería de imágenes/videos y exportación CRM `CSV/XLSX`. |
| **9** | **VenBaila Eventos (`ONMIPAY · EventGate`)** | Eventos & Competencias en Vivo | Implementación real de la vertical **EventGate** (`Express 5 · PostgreSQL V001–V015 · Socket.IO · React 19 + MUI v9`). **5 superficies sincronizadas** (Portal Público, Admin, Operación en Vivo [Check-in, Backstage, Presentador, Jurado offline, CEV], Pantalla Broadcast 16:9 y Wallet PWA), **Motor de Integridad y Anomalías (MIE)**, registro OTP, Twilio WhatsApp, chat en vivo y preparación de cobros/webhooks con `ONMIPAY MerchantPay`. |

---

## 🧭 Hitos de Trayectoria Ejecutiva (1986 – 2026)

- **2022 – Actualidad · Arquitecto Principal & Consultor Independiente:**
  - **Neo-Emisión & Adquirencia Cloud (`NextPos Cloud`):** Mastercard NEP, PCI DSS 4.0 (AWS/Equinix), Bóveda PAN-Safe + FPE (`AES-FF1`), `CloudProcessing`, `CloudCardIssuer`, `CloudPos` (Tap on Phone / CPOS) y `CloudPaymentFlow`.
  - **Diagnóstico & Migración Switch IBM i / AS400 (`TRANRED`):** Evaluación de obsolescencia Postilion, RFP formal, Motor de Liquidación multicapa (MDR, retenciones, Tasa BCV), Cutoff & `JOB CL`, reportes `SUDEBAN/BCV/IEET` y cifrado `AES-256` en HSM.
  - **Seguridad POS ↔ Switch:** Transparencia criptográfica, custodia `BDK/ZMK/MAK`, `DUKPT`, `MAC`, `mTLS`, maestro `TID/MID`, conciliación tripartita y pruebas de carga `TPS`.
  - **Plataforma Modular Multi-Vertical (`ONMIPAY`):** `OnmiBoard`, `OnmiPayout`, `MerchantPay` + 5 verticales (`TransitFlow`, `DinnerPoint`, `EventGate`, `StayHub`, `ShopFlex`) y Facturación Digital SENIAT.
- **2010 – 2022 · Gerente de Servicios Tecnológicos & Especialista de Proyectos IV (Banesco / PartNet Group / Advisor Consulting):** Red Local Naiguatá (POS/ATM/Biométricos), Nuevo Core de TDC, mandatos **BIN 8 / Master Debit / Visa Debit**, migración **IST 7.7 SP15** y **Adapty One Step**, **Adquirencia AMEX** y migraciones Chip EMV, Remesas Internacionales, POS 3G/4G y Arquitectura de Pruebas DataStage.
- **1995 – 2009 · BI, Data Warehouse & Pionero en Banca Digital (LP Informática / Banesco / BIV / Seguros Bolívar):** Modelamiento Data Warehouse & ETL (`DataStage`, `RPGLE`), cubos OLAP (`ESSBASE`, `SQL Server Analysis Services`); coordinación pionera de **BanescOnline (Internet Banking)**, **BancoCasa**, **BancoBolsillo** (EverSystems) e infraestructura **EDI**.
- **1986 – 1995 · Liderazgo en Core de Seguros & Migraciones:** Sub-Gerencia de Producción/Desarrollo y migraciones de cores HP-3000 / C hacia IBM S/38 y AS/400.

---

## 🛠️ Stack Tecnológico & Estándares

- **Medios de Pago:** `ISO 8583 (87/93)` · `EMVCo / BER-TLV` · `M/Chip Advance` · `Mastercard NEP / DMAS / IPM` · `CPV` · `3-D Secure 2.2` · `MDES / CoF` · `dCVV2` · `IST 7.7` · `Postilion` · `Adapty`
- **Cloud & Criptografía:** `PCI DSS 4.0` · `AWS Payment Cryptography (HSM)` · `CloudHSM` · `AWS KMS / SigV4` · `AWS Cognito` · `Terraform` · `HAProxy` · `Gitleaks` · `DUKPT / BDK / ZMK / MAK` · `FPE AES-FF1 / AES-256` · `mTLS` · `Cell-Based Arch`
- **Ingeniería & IA:** `TypeScript 5.9` · `Node.js 22/24` · `NestJS` · `Express 5` · `Next.js` · `React 19 / Vite / MUI v9 / Tailwind` · `Flutter / Dart` · `OpenAPI (TS + Dart)` · `PostgreSQL 16/17 (RLS / dbmate)` · `SQLite WAL` · `Redis / BullMQ` · `Socket.IO` · `MikroTik API` · `Docker` · `PM2` · `Jest` · `AI Agents (SSE / Tool-Use)`
- **BI & Legacy Enterprise:** `IBM i / AS400 (RPG ILE, COBOL/400, CL)` · `IBM S/390 (COBOL-DB2, Natural/Adabas)` · `Data Warehouse` · `DataStage ETL` · `ESSBASE` · `OLAP` · `Oracle / SQL Server / Sybase` · `EDI`

---

## 🎓 Formación Académica & Certificaciones

- **Licenciado en Administración, Mención Informática** — Universidad Nacional Experimental Simón Rodríguez (UNESR)
- **Técnico Superior Universitario (TSU) en Informática** — Instituto Universitario de Tecnología Región Capital (IUT-RC)
- **Formación Ejecutiva:** Gerencia de Proyectos & **PMBOK 5ta Ed.** (Banesco) · **Fundamentos ITIL V3** (Banesco) · **DataStage / OLAP** · **EDI Avanzado / Gentran** · **IBM AS/400 & HP-UX**

---

## 🤝 Servicios de Consultoría & Colaboración

- **Arquitectura de Emisión & Adquirencia Cloud** (Bancos, Procesadores, Fintechs, Programas Prepago/Débito Virtual & Físico)
- **Certificación Mastercard / EMV 100% Full Grade & CPV**
- **Diagnóstico, RFP y Migración de Switches Legacy (Postilion / IST / AS400 → IBM i o AWS)**
- **Modernización PCI DSS 4.0, Bóvedas PAN-Safe, AWS HSM & Criptografía POS–Switch (DUKPT)**
- **Automatización de Clearing IPM (N0→N3), Liquidación Multicapa, BI & Copilotos IA PCI-Safe**

---

## 📫 Contacto

- 📍 **Ubicación:** Caracas, Venezuela · Disponible Remoto Internacional (LATAM · EE. UU. · Europa)
- ✉️ **Email:** [ynturbis@gmail.com](mailto:ynturbis@gmail.com) · [ynturbis@hotmail.es](mailto:ynturbis@hotmail.es)
- 📱 **WhatsApp / Teléfono:** [+58 414 2485550](https://wa.me/584142485550)
- 🌐 **Portafolio Web:** [leonardo-pedroza.github.io](https://leonardo-pedroza.github.io)
- 🐙 **GitHub:** [github.com/leonardo-pedroza](https://github.com/leonardo-pedroza) · [github.com/LP-Informatica](https://github.com/LP-Informatica)
