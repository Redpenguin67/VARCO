<div align="center">

<img src="assets/logo.png" width="160" alt="VARCO">

# VARCO

![Versione](https://img.shields.io/badge/versione-1.0.10-c0392b) ![Sistemi](https://img.shields.io/badge/Linux_·_Windows-0078d4) ![Licenza](https://img.shields.io/badge/Licenza-MIT-blue)

[![Scarica il .deb](https://img.shields.io/badge/⬇_Scarica-rp--varco__1.0.10__all.deb-c0392b?style=for-the-badge&logo=debian&logoColor=white)](https://github.com/Redpenguin67/VARCO/releases/download/v1.0.10/rp-varco_1.0.10_all.deb)

</div>

---

## 🎯 A cosa serve

**Verifica Attiva, Ricognizione e Classificazione Obiettivi** — scanner di vulnerabilità di host e rete.

## ✨ Che cosa fa

- 🔌 **Porte e servizi:** scansione delle 21 porte più usate (FTP, SSH, SMB, RDP, database, web…) con pochi thread paralleli e timeout brevi: discreta e veloce.
- ✅ **Verifica effettiva:** sonde a livello di protocollo su FTP anonimo, SSH, Telnet, SMB, RDP, MySQL, PostgreSQL, Redis e MongoDB: distingue la porta esposta dal servizio confermato sfruttabile.
- 🌐 **Sito web:** header di sicurezza (HSTS, CSP, X-Frame-Options, X-Content-Type-Options), certificato e versioni SSL/TLS, file sensibili esposti (`.git`, `.env`, backup SQL, phpinfo).
- 📍 **Rete e posizione:** paese, città, ISP e provider di hosting del target; prima di iniziare, lo stato della rete locale (interfacce, IP pubblico, TOR / AnonSurf). Se il target non risponde dalla tua connessione, VARCO chiede se proseguire.
- 🛰️ **Fonti esterne:** Shodan InternetDB (gratuito) o Shodan con chiave per porte e CVE note; VirusTotal per la reputazione di dominio e IP (malevolo, sospetto, nessun rilevamento, mai visto).
- 💥 **Attacchi possibili:** fino a 3 distruttivi (EternalBlue, BlueKeep, Redis RCE, MongoDB ransomware…) e 5 probabili (backdoor, persistenza, movimento laterale), con tecniche, impatto e tempi.
- 🧠 **AI e quattro report:** Gemini → Groq: punteggio di rischio, catena d'attacco, azioni prioritarie. A fine scansione, da soli: PDF per i responsabili, HTML tecnico, TXT e JSON.
- 🐧 **Red Penguin OSINT Suite:** chiavi API inserite una volta in IGLOO per tutta la suite: qui solo mascherate, con «Prova». Tema notte/giorno comune.

## Cosa serve

Debian 12+ e derivate (LMDE, Ubuntu 22.04+, Kali) oppure Windows 10/11; Python 3.9+. Nessuna chiave obbligatoria:
senza chiavi VARCO usa Shodan InternetDB e salta i servizi che la chiedono. Le chiavi facoltative (Shodan,
VirusTotal, Gemini, Groq) si inseriscono in **IGLOO**.

## Rischio complessivo

| Livello | Quando |
|---|---|
| 🔴 **Critico** | almeno una vulnerabilità critica (es. database aperto) |
| 🟠 **Alto** | almeno una alta (es. RDP accessibile, SSH datato) |
| 🟡 **Medio** | almeno una media (es. header mancanti) |
| 🟢 **Basso** | solo voci basse o informative |

## Installazione

```bash
sudo apt install ./rp-varco_<versione>_all.deb
rp-varco                  # oppure la voce «VARCO» nel menu
```

Il pacchetto è autosufficiente: installa le dipendenze, crea la voce di menu e le cartelle. Per Windows c'è il
setup `VARCO-<versione>-setup.exe`.

## Uso lecito

Da usare solo su sistemi propri o con autorizzazione scritta del titolare: la scansione di sistemi altrui senza
consenso può costituire reato.

---
Red-Penguin · Antonio Mazzeo · IamRedPenguin@proton.me · licenza MIT (grafica riservata)

## ⬇️ Scarica

Versione **1.0.10** · 🐧 Linux · 🪟 Windows (setup.exe)

| File | Che cos'è |
|---|---|
| [`rp-varco_1.0.10_all.deb`](https://github.com/Redpenguin67/VARCO/releases/download/v1.0.10/rp-varco_1.0.10_all.deb) | 📦 Pacchetto per Linux |
| [`VARCO-1.0.10-setup.exe`](https://github.com/Redpenguin67/VARCO/releases/download/v1.0.10/VARCO-1.0.10-setup.exe) | 🪟 Setup per Windows |
| [`VARCO_v1.0.10_Scheda.pdf`](https://github.com/Redpenguin67/VARCO/releases/download/v1.0.10/VARCO_v1.0.10_Scheda.pdf) | 📄 Scheda |
| [`VARCO_v1.0.10_Manuale_Operativo.pdf`](https://github.com/Redpenguin67/VARCO/releases/download/v1.0.10/VARCO_v1.0.10_Manuale_Operativo.pdf) | 📘 Manuale operativo |
| [`VARCO_Credits.pdf`](https://github.com/Redpenguin67/VARCO/releases/download/v1.0.10/VARCO_Credits.pdf) | 🏷️ Credits |

Tutti i file sono anche nella [Release v1.0.10](https://github.com/Redpenguin67/VARCO/releases/tag/v1.0.10); la versione precedente è fra le [Release](https://github.com/Redpenguin67/VARCO/releases).

## 🚀 Installazione su Linux

Scarica i file nella stessa cartella, apri un terminale lì e installa:
```bash
sudo apt install ./rp-varco_1.0.10_all.deb
```
Lo trovi nel menu principale, categoria **Red Penguin OSINT Suite**, o con il comando `rp-varco`. Si installa sopra la versione precedente: i parametri restano. I documenti sono anche in `/usr/share/doc/rp-varco/`.

Se la cartella è nella tua home, alla fine apt può scrivere «Lo scaricamento è eseguito come root, ma non in una sandbox…»: è solo un avviso, l'installazione è completa.

## 🪟 Windows

Scarica [`VARCO-1.0.10-setup.exe`](https://github.com/Redpenguin67/VARCO/releases/download/v1.0.10/VARCO-1.0.10-setup.exe) e avvialo: installa il programma con il suo menu Start; si disinstalla dal Pannello di controllo. Provato su Windows 11.

> [!IMPORTANT]
> **Avviso dell'antivirus.** Alcuni motori antivirus possono segnalare il `setup.exe` o il programma installato
> come sospetti. Sono **falsi positivi**: una reazione frequente ai programmi Python trasformati in eseguibile e
> **non firmati digitalmente**. Confronta l'impronta SHA-256 qui sotto e guarda il referto pubblico di VirusTotal.

| File | SHA-256 | VirusTotal |
|---|---|---|
| `VARCO-1.0.10-setup.exe` | `ddf2a1dcc47e6087225b83fd7c05436671529ebc9f6a732ed314e64cdc99f209` | [Referto](https://www.virustotal.com/gui/file/ddf2a1dcc47e6087225b83fd7c05436671529ebc9f6a732ed314e64cdc99f209) |

- **PowerShell:** `Get-FileHash .\VARCO-1.0.10-setup.exe -Algorithm SHA256`
- Al primo avvio Windows può mostrare *«Windows ha protetto il PC»* (SmartScreen) perché il file non è firmato: verificata l'impronta, scegli **Ulteriori informazioni → Esegui comunque**.

## 🔎 Impronte SHA-256

```
b59e45ebb12be0d754f0db791c3d27bb9594dee7dc4eccb1fef1d820857b97ac  rp-varco_1.0.10_all.deb
ddf2a1dcc47e6087225b83fd7c05436671529ebc9f6a732ed314e64cdc99f209  VARCO-1.0.10-setup.exe
```
Su Linux: `sha256sum <nome del file>`. Ogni nuova versione ha impronte diverse: confronta sempre con questa pagina.

## ⚖️ Uso lecito

> [!WARNING]
> Usa questo programma solo su sistemi, reti e dati di cui sei responsabile o per cui hai un'autorizzazione scritta. L'autore declina ogni responsabilità per un uso non corretto o illegale del software.

---

<div align="center">

⬅️ **[Torna a Red Penguin OSINT Suite](https://redpenguin67.github.io/suite.html)**

<sub>Powered by Red-Penguin 🐧 · licenza MIT · <a href="mailto:IamRedPenguin@proton.me">IamRedPenguin@proton.me</a></sub>

</div>
