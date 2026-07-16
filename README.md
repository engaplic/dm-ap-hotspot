# DM-AP Hotspot Page Suite

Página de login (portal cativo) customizada para o iPortal do DM-AP (Datacom), estilo minimalista.

## Uso

No AP, baixe o pacote direto via HTTPS e ative como page-suite:

```
copy https://raw.githubusercontent.com/engaplic/dm-ap-hotspot/master/hotspot.zip flash:/portal/zip/hotspot.zip
```

```
web-auth template iportal
 page-suite hotspot
```

## Estrutura

Arquivos soltos na raiz do zip (sem pasta), como o iPortal exige:

- `login.htm` / `login_mobile.htm` — página de login
- `online.htm` / `online_mobile.htm` — página pós-login (conectado)
- `offline.htm` / `offline_mobile.htm` — página pós-logout (desconectado)
- `check_offline.htm` / `check_offline_mobile.htm` — página de fallback (herdada de fábrica, não modificada)
- `style/` — CSS e assets
- `favicon.ico`

## Contrato exigido pelo firmware (não alterar)

- Formulário de login faz POST para `./login.htm` preservando `location.search` (carrega `userip`/`usermac`), com campos `username`, `password`, e hidden `lang` + `signname=Red-Giant`.
- Mensagem de erro: script injetado via `<script src="errormessage"+location.search>` dentro de um elemento com id `errormsg`.
- Página conectado: `<script src="getonlineinfo"+location.search>` dentro de um elemento com id `availtime`, que popula `username`, `userip`, `usermac`, `ssid`, `usedtime`.
- Página desconectado: `<script src="getofflineinfo"+location.search>` dentro de um elemento com id `timeused`.

Fora isso (HTML, CSS, estrutura visual), é livre pra redesenhar.
