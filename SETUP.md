# MemorIA — Instalación e infraestrutura

[English](SETUP.en.md) · [Filosofía e estrutura](README.md)

Esta guía describe unha infraestrutura de referencia para MemorIA. Non é obrigatoria: o sistema mínimo é unha carpeta con ficheiros Markdown e un editor. A infraestrutura engádese cando fai falta sincronizar, versionar ou facer backups.

## 1. Topoloxía de referencia

```text
Portátil / escritorio ── Syncthing ── Servidor sempre aceso ── Syncthing ── Móbil
        │                                  │
        └────────── Tailscale ─────────────┘
                                           ├── Git (opcional)
                                           └── Backup
```

Roles:

| Dispositivo | Rol |
|---|---|
| Portátil / escritorio | Edición principal, Git habitual e control de cambios. |
| Servidor | Nodo permanente de sincronización, historial opcional e backups. |
| Móbil | Captura, lectura e edición lixeira. |

O servidor permite sincronizar aínda que os outros dispositivos estean apagados. Non é imprescindible para comezar.

## 2. Requisitos

- Unha carpeta local en cada dispositivo.
- Syncthing nos dispositivos Linux e Syncthing-Fork en Android.
- Tailscale se queres unha rede privada entre dispositivos.
- Un editor Markdown: Obsidian, Logseq, VS Code, Neovim ou calquera editor de texto.
- Git se queres historial de cambios.
- Restic ou Borg se queres backups independentes.
- Opcional: ImageMagick e Python para optimizar imaxes.

## 3. Mínimo viable sen servidor

1. Crea unha carpeta local, por exemplo `~/memoria`.
2. Copia a estrutura de MemorIA.
3. Abre a carpeta co editor.
4. Comeza a capturar en `00-Inbox`.

Non fai falta sincronización, Git nin backups para probar o método. Cando o sistema che sirva, engade capas.

## 4. Preparar directorios

Rutas de exemplo:

| Dispositivo | Directorio |
|---|---|
| Portátil | `~/memoria/` |
| Servidor | `/srv/memoria/` |
| Móbil | `/storage/emulated/0/Documents/memoria/` |

Recomendacións:

- Usa nomes en minúsculas para as rutas.
- Evita espazos e caracteres especiais.
- Mantén a mesma estrutura en todos os dispositivos.
- Non crees dúas carpetas sincronizadas co mesmo contido.

## 5. Tailscale

Tailscale crea unha rede privada entre os dispositivos. É opcional, pero moi útil para o móbil e para acceder ao servidor fóra da casa.

### Instalación

En Linux:

```bash
sudo apt update
sudo apt install tailscale
sudo systemctl enable --now tailscaled
sudo tailscale up
```

En Android, instala Tailscale desde a tenda de aplicacións e autentícao coa mesma conta.

### Enderezos

Obtén a IP Tailscale do servidor:

```bash
tailscale ip -4
```

Usa esa IP para configurar Syncthing, por exemplo:

```text
tcp://100.x.x.x:22000
```

### Opcional: limitar Syncthing á rede privada

En Syncthing, en `Settings → Connections`:

| Parámetro | Valor |
|---|---|
| Global Discovery | Desactivado |
| Local Discovery | Desactivado |
| Enable Relaying | Desactivado |
| NAT Traversal | Desactivado |
| Sync Protocol Listen Addresses | `tcp://0.0.0.0:22000` |

Despois, limita o acceso co firewall ou coas ACL de Tailscale. Non expoñas a interface de Syncthing a Internet.

## 6. Syncthing

### Instalación en Linux

```bash
sudo apt update
sudo apt install syncthing
systemctl --user enable --now syncthing.service
```

No servidor, permite que o servizo siga activo sen sesión aberta:

```bash
sudo loginctl enable-linger "$USER"
```

A interface web local está en:

```text
http://localhost:8384
```

### Android

Instala:

- Syncthing-Fork (F-Droid).
- Tailscale.
- Obsidian ou outro editor Markdown.

Permite o inicio automático, a execución en segundo plano, o acceso ao almacenamento e o uso de datos móbiles. Desactiva a optimización de batería para Syncthing-Fork e Tailscale.

### Vincular dispositivos

1. Abre Syncthing no servidor.
2. En `Actions → Show ID`, copia o identificador.
3. No portátil, escolle `Add Remote Device`.
4. Introduce o identificador do servidor.
5. Acepta a solicitude no servidor.
6. Repite o proceso co móbil.

Configuración recomendada do dispositivo remoto:

| Parámetro | Valor |
|---|---|
| Device Name | Servidor / Portátil / Móbil |
| Addresses | `tcp://IP_TAILSCALE:22000` |
| Introducer | Non |
| Auto Accept | Non |

### Compartir a carpeta

No dispositivo que xa ten a carpeta:

| Parámetro | Valor |
|---|---|
| Folder Label | MemorIA |
| Folder ID | memoria |
| Folder Path | Ruta local |
| Folder Type | Send & Receive |
| Watch for Changes | Activado |
| Full Rescan Interval | 3600 segundos |

No resto de dispositivos, acepta a carpeta compartida e usa o mesmo `Folder ID`.

### Versionado no servidor

No servidor, activa o versionado da carpeta:

| Parámetro | Valor |
|---|---|
| File Versioning | Staggered File Versioning |
| Maximum Age | 365 días |
| Watch for Changes | Activado |

O versionado de Syncthing é unha axuda para recuperar cambios substituídos; non substitúe un backup.

### Exclusións

Copia `.stignore.example` a `.stignore` en cada dispositivo:

```text
/.git
/.obsidian
/.stfolder
/.stversions
*.sync-conflict-*
```

Notas:

- `.stignore` é local de cada dispositivo e non se sincroniza.
- `.git` non debe viaxar entre dispositivos.
- `.obsidian` contén configuración local do editor.
- `.stversions` é o historial de Syncthing.
- Os ficheiros de conflito deben revisarse, non ignorarse automaticamente.

## 7. Editor

### Obsidian

1. Abre Obsidian.
2. Escolle `Open folder as vault`.
3. Selecciona a carpeta local.
4. Non sincronices `.obsidian` entre dispositivos.

Obsidian traballa directamente cos ficheiros. Syncthing encárgase da sincronización de forma independente.

### Alternativas

- Logseq.
- VS Code con extensións Markdown.
- Neovim.
- Calquera editor de texto.
- Scripts e ferramentas CLI.

O editor é unha capa substituíble. Evita sintaxe exclusiva de plugins se queres que os ficheiros sigan sendo portables.

## 8. Git opcional no equipo habitual

Git non forma parte do núcleo de MemorIA. É unha capa opcional para conservar historial.

Recomendación: **ter o repositorio no equipo de traballo habitual**, normalmente o portátil. Así os cambios fanse onde se edita e o historial segue o fluxo real de traballo.

### Inicializar

```bash
cd ~/memoria
git init
git add -A
git commit -m "Inicialización de MemorIA"
```

### Exclusións

Usa un `.gitignore` como este:

```gitignore
.obsidian/
.stversions/
.stfolder/
.stignore
*.sync-conflict-*
.DS_Store
Thumbs.db
```

### Repositorio bare no servidor

Como copia do historial, podes crear un repositorio bare fóra da carpeta sincronizada:

```bash
mkdir -p ~/git
git init --bare ~/git/memorIA.git
```

No portátil:

```bash
git remote add origin usuario@servidor:git/memorIA.git
git push -u origin HEAD
```

### Snapshot automático opcional

Script de exemplo no portátil:

```bash
#!/bin/sh
cd "$HOME/memoria" || exit 1
git add -A
if ! git diff --cached --quiet; then
    git commit -m "Snapshot $(date +%F)"
    if git remote get-url origin >/dev/null 2>&1; then
        git push
    fi
fi
```

Podes executalo manualmente, cun cron ou cun systemd timer. Se usas Git no portátil, os backups deben incluír `.git` ou o repositorio bare remoto.

### Alternativa: Git no servidor

Se o portátil non está aceso con frecuencia, podes ter o repositorio Git no servidor. Nese caso:

- Inicializa Git despois de ter o contido inicial.
- Exclúe `.git` de Syncthing.
- Fai snapshots nunha ventá tranquila.
- Inclúe `.git` nos backups.

Non manteñas dous repositorios Git activos sobre a mesma carpeta de traballo.

## 9. Backups

A sincronización non é un backup. Un borrado ou unha corrupción propágase por Syncthing.

Recomendación: Restic ou Borg cun destino independente.

### Restic: exemplo

```bash
export RESTIC_REPOSITORY=/mnt/backup/memoria
export RESTIC_PASSWORD_FILE="$HOME/.config/restic/memoria.pass"

restic init
restic backup "$HOME/memoria" --exclude .obsidian --exclude .stversions
restic check
restic snapshots
```

Proba de restauración:

```bash
restic restore latest --target /tmp/restore-memoria
```

### Criterios

- 3-2-1: tres copias, dous medios, unha fóra.
- Inclúe o historial Git se vive no portátil.
- Inclúe o repositorio bare se o usas.
- Exclúe `.obsidian`, `.stversions` e temporais.
- Cifra os backups.
- Proba restauracións periodicamente.
- Non dependas do versionado de Syncthing como único backup.

## 10. Conflitos

Syncthing replica ficheiros, pero non fusiona contido. Se editas o mesmo Markdown en dous dispositivos sen sincronizar, pode aparecer:

```text
Nota.sync-conflict-20261204-110000-ABC1234.md
```

Localiza conflitos:

```bash
find . -type f -name '*.sync-conflict-*'
```

Revisa ambas as versións, integra os cambios manualmente e elimina a copia de conflito cando estea resolta. Non borres un conflito sen lelo.

## 11. Checklist de validación

- [ ] Crear unha nota no portátil e vela no servidor e no móbil.
- [ ] Editar no móbil e vela no portátil.
- [ ] Engadir unha imaxe e comprobar a sincronización.
- [ ] Apagar o portátil e editar no móbil.
- [ ] Reiniciar o servidor e comprobar o arranque automático.
- [ ] Verificar que `.git` e `.obsidian` non se sincronizan.
- [ ] Recuperar unha versión anterior.
- [ ] Restaurar un backup nun directorio temporal.
- [ ] Comprobar que os conflitos se detectan e se resolven.

## 12. Seguridade e privacidade

- Usa Tailscale ACLs ou firewall para limitar o acceso.
- Non expoñas a interface de Syncthing a Internet.
- Usa SSH con claves.
- Cifra os backups.
- Non gardes contrasinais, claves nin tokens na carpeta.
- Separa o material sensible nun dominio privado.
- Non publiques repositorios persoais.
- Revisa o historial Git antes de compartir: pode conter información eliminada.
- Se usas IA na nube, non envíes datos privados sen permiso explícito.

## 13. Problemas frecuentes

### Syncthing non arranca

```bash
systemctl --user status syncthing.service
```

No servidor, comproba que o usuario ten linger activo:

```bash
sudo loginctl enable-linger "$USER"
```

### Syncthing non sincroniza

- Comproba que os dispositivos están conectados.
- Revisa o `Folder ID`.
- Revisa os enderezos Tailscale.
- Comproba o firewall.
- Verifica que a carpeta está en `Send & Receive`.
- Revisa `.stignore`.

### Android non sincroniza en segundo plano

- Permite o inicio automático.
- Desactiva a optimización de batería.
- Permite datos en segundo plano.
- Comproba o acceso ao almacenamento.

### Git bloqueado

Se existe `.git/index.lock`, asegúrate de que non hai outro proceso Git en execución e elimínao con coidado.

### Permisos

Os ficheiros deben pertencer ao usuario que executa Syncthing e Git. Evita misturar `sudo` coa carpeta de datos.

## 14. Referencias

### Método

- David Allen, *Getting Things Done: The Art of Stress-Free Productivity* (2001; edición revisada 2015). <https://gettingthingsdone.com/>
- Sönke Ahrens, *How to Take Smart Notes: One Simple Technique to Boost Writing, Learning and Thinking* (2017; segunda edición 2022).
- Niklas Luhmann, “Kommunikation mit Zettelkästen. Ein Erfahrungsbericht” (1981); tradución inglesa: “Communicating with Slip Boxes”. <https://luhmann.surrey.ac.uk/thinking/communicating-with-slip-boxes>

### Ferramentas

- Syncthing: <https://docs.syncthing.net/>
- Syncthing, autoarranque: <https://docs.syncthing.net/users/autostart.html>
- Syncthing, exclusións: <https://docs.syncthing.net/users/ignoring.html>
- Syncthing, versionado: <https://docs.syncthing.net/users/versioning.html>
- Obsidian: <https://obsidian.md/help/>
- Tailscale: <https://tailscale.com/kb/>
- Git: <https://git-scm.com/doc>
- Restic: <https://restic.readthedocs.io/>
- BorgBackup: <https://borgbackup.readthedocs.io/>
- Creative Commons BY-SA 4.0: <https://creativecommons.org/licenses/by-sa/4.0/>

---

**As aplicacións son substituíbles. O coñecemento é o patrimonio.**
