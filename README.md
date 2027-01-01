<div align="center">
  <img src="https://raw.githubusercontent.com/ihafooza/ihafooza/main/assets/banner.svg" width="100%" alt="Ahmed Hafez — ERPNext / Frappe developer and systems administrator" />
</div>

<h3 align="center">I build and run the software an e-commerce business actually depends on.</h3>

<p align="center">
  <a href="https://www.tasawwq.com"><img src="https://img.shields.io/badge/Website-tasawwq.com-E00000?style=flat-square&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="mailto:ihafooza@outlook.sa"><img src="https://img.shields.io/badge/Email-ihafooza@outlook.sa-0B0E14?style=flat-square&logo=minutemailer&logoColor=white" alt="Email" /></a>
  <img src="https://img.shields.io/badge/Based%20in-Egypt-0B0E14?style=flat-square&logo=googlemaps&logoColor=white" alt="Egypt" />
</p>

---

### About

I run the full technical stack at [Tasawwq](https://www.tasawwq.com), an Egypt–UAE trading company: the ERPNext instance, the WooCommerce storefront, the WhatsApp automation that talks to customers and staff, and the Linux servers underneath all of it.

I work close to the business rather than behind a ticket queue. When a process breaks I trace it to the root — a checkout that double-submits, a stock count that drifts, a sync that silently returns 401 — and fix the cause, not the symptom.

Founder of **Hafooza Core**, building ERP and automation systems for small businesses.

### Stack

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/ERPNext%20v15-0B0E14?style=flat-square&logo=frappe&logoColor=white" />
  <img src="https://img.shields.io/badge/Frappe%20Framework-0B0E14?style=flat-square" />
  <img src="https://img.shields.io/badge/MariaDB-003545?style=flat-square&logo=mariadb&logoColor=white" />
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" />
</p>
<p>
  <img src="https://img.shields.io/badge/Linux%20Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" />
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailscale-242424?style=flat-square&logo=tailscale&logoColor=white" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
</p>
<p>
  <img src="https://img.shields.io/badge/WooCommerce-96588A?style=flat-square&logo=woocommerce&logoColor=white" />
  <img src="https://img.shields.io/badge/WordPress-21759B?style=flat-square&logo=wordpress&logoColor=white" />
  <img src="https://img.shields.io/badge/WhatsApp%20Automation-25D366?style=flat-square&logo=whatsapp&logoColor=white" />
  <img src="https://img.shields.io/badge/Telegram%20Bot%20API-26A5E4?style=flat-square&logo=telegram&logoColor=white" />
  <img src="https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white" />
  <img src="https://img.shields.io/badge/MCP%20Servers-0B0E14?style=flat-square" />
</p>

### Selected work

<table>
<tr>
<td width="50%" valign="top">

**Tasawwq — ERPNext and WooCommerce operations**

A 500-product storefront synced both ways with ERPNext, two WhatsApp bots running order confirmation and staff attendance, and a monitoring dashboard watching eleven classes of failure across the site, the ERP, the bots, the cameras and the network.

<a href="https://github.com/ihafooza/tasawwq-case-study"><b>Read the case study →</b></a>

</td>
<td width="50%" valign="top">

**What it took**

- A custom Frappe app carrying the business logic, in Python and JavaScript
- A sync designed around a CDN that blocks inbound API calls
- Order creation made idempotent after tracing 17 of 31 cancellations to double-submits
- Linux, Nginx, MariaDB, backups and a zero-trust network with no public attack surface

</td>
</tr>
</table>

### Open source

<table>
<tr>
<td width="50%" valign="top">

**erpnext-mcp-server**

An MCP server that lets an AI assistant inspect a live ERPNext site without a browser login — health, diagnosis, logs, orders, stock, backup age, open faults. Nine tools, read-only by default, with `restart` and SQL gated behind a flag on the server itself. Node, 55 tests.

<a href="https://github.com/ihafooza/erpnext-mcp-server"><b>Repository →</b></a>

</td>
<td width="50%" valign="top">

**whatsapp-order-bot**

A WhatsApp order-confirmation bot on the official Cloud API: confirm, change the address, cancel, exactly one reminder inside business hours, and hand off to a human when someone asks a real question. Zero dependencies, 77 tests, runs a full demo conversation with no Meta account.

<a href="https://github.com/ihafooza/whatsapp-order-bot"><b>Repository →</b></a>

</td>
</tr>
<tr>
<td width="50%" valign="top">

**frappe-arabic-tools**

Tafqeet — an invoice total written out in Arabic words, with the dual and plural forms Egyptian and Gulf tax invoices require — plus Arabic date formatting and an RTL invoice print format. Pure Python, 23 passing tests.

<a href="https://github.com/ihafooza/frappe-arabic-tools"><b>Repository →</b></a>

</td>
<td width="50%" valign="top">

**erpnext-runbook**

The operations notes I run ERPNext v15 by in production: backup and restore, upgrading, monitoring, incident response, security hardening and a bench cheatsheet — written from the failures that actually cause downtime.

<a href="https://github.com/ihafooza/erpnext-runbook"><b>Repository →</b></a>

</td>
</tr>
<tr>
<td width="100%" colspan="2" valign="top">

**wp-rtl-polish**

A single-file WordPress must-use plugin that fills the Arabic strings a theme's translation files miss and fixes the RTL layout problems themes ship with, without overriding translations that already exist.

<a href="https://github.com/ihafooza/wp-rtl-polish"><b>Repository →</b></a>

</td>
</tr>
</table>

### How I work

- **Trace it to the cause.** A number that looks wrong is a symptom; I find the line that produced it.
- **Prefer the boring fix.** A shared secret and a token check beats a clever workaround.
- **Ship the unglamorous part too.** Backups, logs and a restart policy are part of the feature.
- **Write it down.** The person after me should not have to reverse-engineer it.

---

<p align="center">
  <i>Open to remote ERPNext / Frappe work and contract engagements.</i><br/>
  <a href="mailto:ihafooza@outlook.sa">ihafooza@outlook.sa</a>
</p>
