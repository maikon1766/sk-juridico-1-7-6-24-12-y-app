# ⚖️ SK Jurídico 1.7.6 — 15/11: 🧰 Ferramentas dentro dele · 💬 Meu Chat · 🔗 Links fixos · chave de qualquer IA

- **Botões novos na tela principal:** 💬 **Meu Chat** (o chat livre completo), 🔗 **Links** (Colador com 📌 links fixos) e 🧰 **Ferramentas**.
  Cada um abre na sua janelinha (iframe), dentro do jurídico: Meu Chat, Mini Jurídico, Caça-Bug, Montador Universal, Colador, 🦙 Ollama, Verificador de Citações, Calculadora da Sentença (+ Auditoria e Comparador, que já eram telas dele).
- **🔑 Chave própria** reconhece qualquer chave pelo começo: Gemini (AIza… e a nova **AQ.…**), Claude (sk-ant-, antes era confundida com a do ChatGPT), Groq, OpenRouter, Perplexity, xAI, ChatGPT e `ollama`.
  - **🔄 Ver modelos**: pergunta ao provedor quais modelos existem hoje; toque no que quiser.
  - **✏️ Prefixos**: se mudarem o começo das chaves, cadastre o novo (uma linha: `começo | nome | endereço | modelo`). Fica no aparelho.
  - **🦙 Procurar o Ollama**: abre a página do Ollama (liga, baixa e escolhe o modelo).
- **Modelos novos num lugar só** (`shared/modelos-ia.ts`): Gemini 3.8 Flash, Gemini 3.1 Pro, Claude Sonnet 5.5. Sem mexer no código: `dados/.env` → `GEMINI_RAPIDO=` / `GEMINI_FORTE=` / `CLAUDE_MODELO=`.
- **🛟 Reserva do Gemini:** se o Google tirar um modelo do ar (erro 404), tenta o próximo da lista sozinho e guarda o que funcionou.
- Os nomes velhos guardados no aparelho (Gemini 2.0, Claude 3.5) são trocados sozinhos pelos novos.
- A chave nova do Gemini (**AQ.**) funciona em tudo (antes só a AIza).

---

# ⚖️ SK Jurídico 1.7.5 — 15/11: celular sem "falta servidor" e processo grande inteiro

- **No celular (Termux, pelo 💻 Terminal do Laboratório):** o `npm run dev` agora **espera o servidor ficar pronto** e só depois liga a tela. Antes a tela abria primeiro e tudo dava "falta servidor". Quando aparecer **✅ Servidor pronto**, abra a porta **5173** (👁 Visualizar → 5173).
- Se o servidor parar antes de ficar pronto, ele avisa com **❌** — mande um print das linhas amarelas `[servidor]`.
- **Importar PDF:** lia no máximo 500 páginas e cortava o resto. Agora lê o processo inteiro.

# ⚖️ SK Jurídico 1.7.4 — 14/11: botões de voltar/avançar e tela maior no PC

- No programa do PC aparece uma barrinha no canto de baixo: **⬅ voltar · ➡ avançar · 🔍− · 🔍+** (diminuir/aumentar a tela).
- A tela já abre **maior** (115%) e **maximizada**. O tamanho que você escolher fica guardado (SK-Juridico\tamanho-da-tela.txt).
- Atalhos: Ctrl + / Ctrl − / Ctrl 0 (tamanho) · Alt ← / Alt → (voltar/avançar).

# ⚖️ SK Jurídico 1.7.3 — 13/11: as regras do Dr. Maikon de volta na IA

A IA da versão final estava mandando fazer o contrário do que você quer: "no MÍNIMO 15 páginas",
"no mínimo 5 julgados com ementa" e "cite doutrina" — é isso que faz a IA INVENTAR jurisprudência.
Agora (arquivo `server/routes/ai.ts`):
- **No MÁXIMO 15 páginas**, objetiva e incisiva (sem enchimento).
- **Jurisprudência SÓ das ementas que você fornece**; se vierem várias, ela escolhe as **2 mais fortes**,
  cita tribunal, processo e data exatamente como vieram, resume e destaca o trecho principal.
  Sem ementa fornecida → ela escreve [INSERIR JURISPRUDÊNCIA: tema a pesquisar] e não cita nada.
- **Nada de doutrina, súmula ou tema inventado**: só lei e artigo que ela tem certeza que existem.
- A **minuta** primeiro identifica a área e a **peça adequada** ao momento do processo.

# (1.7.2) O PROGRAMA .exe liga o motor sozinho

**Por que antes dava "não existe servidor" em tudo:** o jurídico 1.7 tem duas partes — a **tela** (`client/`)
e o **motor** (`server/`, que salva, chama a IA e consulta os tribunais). Aberto só pela prévia, a tela aparece,
mas o motor fica desligado — aí todo botão fica vermelho. Agora o programa .exe **liga o motor por dentro**.

## 🪟 Como gerar o programa (igual aos outros)
1. No Mini SK: abra este zip como projeto → 🐙 GitHub → crie um repositório **privado** → enviar.
2. No GitHub: **Actions** → **Montar o SK Jurídico** → **Run workflow**.
3. O GitHub monta, **liga o programa de verdade e confere se o motor responde**. Verde ✔ →
   **Releases** → **SK-Juridico-Instalar.exe** (ou o `SK-Juridico-sem-instalar.exe`).
4. Abriu o programa → ele liga o motor → a tela aparece já funcionando. Sem terminal.

- **Seus dados:** `C:\Users\<você>\SK-Juridico\dados` (fácil de achar e de copiar para o HD).
  Sem banco, salva no arquivo `sk-juridico-local-data.json` dessa pasta. Com banco: **Configurações** → cole o endereço do Neon ou do Supabase.
- **Importar processo:** agora até **1 GB** por arquivo (antes 50 MB).
- **Voz Francisco grátis** já vem dentro.
- **Deu erro?** O programa avisa e guarda tudo em `SK-Juridico\registro.txt` — mande esse arquivo para a IA.

---

# ⚖️ SK Jurídico 1.7.1 — versão SIMPLIFICADA (28/10)

O mesmo jurídico 1.7 (com todos os consertos de 28/10 — veja `LEIA-ME-1.7.1.md`),
só que **arrumado do jeito simples**, igual às versões que funcionavam:

```
client/    a TELA (o que você vê)
server/    o MOTOR (salva, chama a IA, consulta tribunais)
shared/    as tabelas do banco
package.json   UM só, com npm (sem pnpm)
```
As pastas de modelos do Replit que não eram usadas foram para `_sobras-do-replit/` (nada foi apagado).
O `electron/` (programa .exe antigo) ficou guardado, ainda sem ajustar para esta arrumação.

## 📱 Jeito mais fácil (sem rodar nada pesado no celular): o GitHub monta
1. No Mini SK: abra este projeto → 🐙 GitHub → mande para um repositório seu.
2. No GitHub: **Actions** → **Montar o SK Jurídico** → **Run workflow**.
3. Verde ✔ → **Artifacts**:
   - **Juridico-abre-pelo-index** → um `index.html` que abre sozinho (celular, PWA, Netlify, pen drive).
   - **Juridico-APK** → o app Android.
   - **Juridico-computador** → a versão com servidor.
   Sem servidor, o 🧩 plano B salva no aparelho e a IA fala direto com o Gemini (pede a sua chave uma vez).

## 💻 No computador (Mini SK para PC → 💻 Terminal, dentro da pasta)
```
npm install
npm run dev
```
Abra **http://localhost:5173** (o servidor fica na 8080).
Sem banco: salva no arquivo `sk-juridico-local-data.json`, aqui na pasta.
Com banco: no app, **Configurações** → cole o endereço do **Neon** ou do **Supabase**; para criar as tabelas: `npm run banco`.

Outros comandos: `npm run index` (gera a versão "abre pelo index" em `dist/index`),
`npm run build` + `npm start` (um programa só, abre em http://localhost:8080).

Deu erro? Botão 🐞 → 📋 Copiar → mande para a IA.
# 📚 Inventário dos códigos
Gerado em 27/12/2026, 17:47:54 pelo Mini SK — 789 código(s), 594 grupo(s).

## Quem faz o quê
- **🔊 Fala (TTS)**: build-server.mjs, client/public/ferramentas/ai-studio/index.html ⭐, client/public/ferramentas/ai-studio/js/ais-tudo.js ⭐, client/public/ferramentas/ai-studio/js/kits-terminal.js ⭐, client/public/ferramentas/ai-studio/js/pc-acoes.js ⭐, client/public/ferramentas/ai-studio/js/pc-extras.js ⭐, client/public/ferramentas/ai-studio/js/receitas.js ⭐, client/public/ferramentas/cacabug/ferramentas/ai-studio/index.html, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/ais-tudo.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/kits-terminal.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/pc-acoes.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/pc-extras.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/receitas.js, client/public/ferramentas/cacabug/ferramentas/catalogador.js, client/public/ferramentas/cacabug/ferramentas/cirurgiao.js, client/public/ferramentas/cacabug/ferramentas/raiox.js, client/public/ferramentas/cacabug/ferramentas/sk-mapa.js ⭐, client/public/ferramentas/cacabug/ferramentas/um-por-um.js, client/public/ferramentas/cacabug/ferramentas/um-por-um/index.html ⭐, client/public/ferramentas/cacabug/js/60-comparar.js, client/public/ferramentas/cacabug/js/80-terminal.js ⭐, client/public/ferramentas/cacabug/js/lib/chat-oficial.js, client/public/ferramentas/cacabug/js/lib/organizar-core.js, client/public/ferramentas/laboratorio-sk/ferramentas/chat-leve.html, client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/40-voz.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/44-voz-ia.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/17-lab-termux.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/18-lab-desmontar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/30-analise.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/80-terminal.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/94-lab-desmontar.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98-combinar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98x-raiox.js, client/public/ferramentas/laboratorio-sk/ferramentas/organizador-codigos.html, client/public/ferramentas/meu-chat/js/40-voz.js, client/public/ferramentas/meu-chat/js/85-config.js, client/public/ferramentas/meu-chat/js/89-kits.js, client/public/ferramentas/meu-chat/js/lib/kits-terminal.js, client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/40-voz.js, client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/44-voz-ia.js, client/public/ferramentas/mini-juridico/ferramentas/limpador.html, client/public/ferramentas/mini-juridico/ferramentas/perito.html, client/public/ferramentas/mini-juridico/js/12-voz.js ⭐, client/public/ferramentas/mini-juridico/js/80-config.js ⭐, client/public/ferramentas/mini-juridico/js/lib/ferr/estudio-historias.js, client/public/ferramentas/mini-juridico/js/lib/ferr/limpador_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/perito_html.js, client/public/ferramentas/mini-sk/js/80-ai.js, client/public/ferramentas/mini-sk/js/83-voz.js, client/public/ferramentas/mini-sk/js/86c-termux.js, client/public/ferramentas/mini-sk/js/88-inventario.js, client/public/ferramentas/mini-sk/js/96-apk.js, client/public/ferramentas/mini-sk/js/96d-exe-minisk.js, client/public/ferramentas/mini-sk/js/lib/ferr-embutidas.js ⭐, client/public/ferramentas/mini-sk/js/lib/lab/30-analise.js, client/public/ferramentas/mini-sk/js/lib/suas/organizador.js, client/public/ferramentas/sk-mapa.html, client/public/ferramentas/um-por-um/js/40-ia.js, client/src/pages/admin.tsx, client/src/pages/codigo.tsx, client/src/pages/jurisprudencia.tsx, client/src/pages/legal-assistant.tsx ⭐, server/routes/settings.ts
- **🔎 OCR**: build-server.mjs, client/public/ferramentas/ai-studio/js/modo-juridico.js ⭐, client/public/ferramentas/ai-studio/js/pc-extras.js ⭐, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/modo-juridico.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/pc-extras.js, client/public/ferramentas/cacabug/ferramentas/cirurgiao.js, client/public/ferramentas/cacabug/ferramentas/conversor-imagem.js, client/public/ferramentas/cacabug/ferramentas/imagem.js, client/public/ferramentas/cacabug/ferramentas/raiox.js, client/public/ferramentas/cacabug/ferramentas/triagem.js, client/public/ferramentas/cacabug/js/60-comparar.js, client/public/ferramentas/laboratorio-sk/ferramentas/conversor-imagem.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/18-lab-desmontar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/94-lab-desmontar.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98x-raiox.js, client/public/ferramentas/meu-chat/js/80-chat.js, client/public/ferramentas/meu-chat/js/lib/ferramentas-montadas.js, client/public/ferramentas/mini-juridico/ferramentas/limpador.html, client/public/ferramentas/mini-juridico/js/lib/ferr/limpador_html.js, client/public/ferramentas/mini-sk/js/88-inventario.js, client/public/ferramentas/mini-sk/js/97-analise.js, client/public/ferramentas/mini-sk/js/lib/ferr-embutidas.js ⭐, client/src/pages/filtrador.tsx, server/routes/upload.ts
- **☁️ Banco online**: build-server.mjs, client/public/ferramentas/cacabug/ferramentas/ai-studio/lib/segredos.js, client/public/ferramentas/cacabug/ferramentas/analisador-projeto.js, client/public/ferramentas/cacabug/ferramentas/banco-neon.js, client/public/ferramentas/cacabug/ferramentas/caca-sql.js, client/public/ferramentas/cacabug/ferramentas/catalogador.js, client/public/ferramentas/cacabug/ferramentas/cirurgiao.js, client/public/ferramentas/cacabug/ferramentas/faxina-sk.js ⭐, client/public/ferramentas/cacabug/ferramentas/laboratorio-html.js ⭐, client/public/ferramentas/cacabug/ferramentas/mapa-rotas.js, client/public/ferramentas/cacabug/ferramentas/porteiro.js, client/public/ferramentas/cacabug/ferramentas/projeto-lab.js, client/public/ferramentas/cacabug/ferramentas/raiox-projetos.js, client/public/ferramentas/cacabug/ferramentas/raiox-zip.js, client/public/ferramentas/cacabug/ferramentas/raiox.js, client/public/ferramentas/cacabug/ferramentas/restaurador.js, client/public/ferramentas/cacabug/ferramentas/sk-mapa.js ⭐, client/public/ferramentas/cacabug/js/60-comparar.js, client/public/ferramentas/cacabug/js/lib/organizar-core.js, client/public/ferramentas/cacabug/js/lib/plano-core.js, client/public/ferramentas/laboratorio-sk/ferramentas/banco-neon.html, client/public/ferramentas/laboratorio-sk/ferramentas/desmontador-backup.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/faxina-sk.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-html.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/04-analisar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/06-scripts.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/projeto-lab.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/replicador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/60-ferramentas.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98x-raiox.js, client/public/ferramentas/laboratorio-sk/ferramentas/organizador-codigos.html, client/public/ferramentas/laboratorio-sk/ferramentas/raio-x-zip.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/testador-apis.html ⭐, client/public/ferramentas/laboratorio-sk/index.html, client/public/ferramentas/meu-chat/js/11-online.js, client/public/ferramentas/meu-chat/js/12-nuvem.js ⭐, client/public/ferramentas/meu-chat/js/13-aovivo.js, client/public/ferramentas/meu-chat/js/14-entrada.js, client/public/ferramentas/meu-chat/js/16-ver-nuvem.js, client/public/ferramentas/meu-chat/js/33-contextos.js, client/public/ferramentas/meu-chat/js/87-cofre.js, client/public/ferramentas/meu-chat/js/lib/ferramentas-montadas.js, client/public/ferramentas/meu-chat/js/lib/guia-versoes.js, client/public/ferramentas/meu-chat/js/lib/nuvem-neon.js ⭐, client/public/ferramentas/meu-chat/js/lib/segredos.js, client/public/ferramentas/meu-chat/js/nuvem-embutida.js, client/public/ferramentas/mini-juridico/ferramentas/banco-neon.html, client/public/ferramentas/mini-juridico/ferramentas/mapa-rotas.html ⭐, client/public/ferramentas/mini-juridico/js/12-online.js, client/public/ferramentas/mini-juridico/js/13-nuvem.js, client/public/ferramentas/mini-juridico/js/14-entrada.js, client/public/ferramentas/mini-juridico/js/17-banco.js, client/public/ferramentas/mini-juridico/js/19-bd.js, client/public/ferramentas/mini-juridico/js/70-ferramentas.js ⭐, client/public/ferramentas/mini-juridico/js/conta-neon-embutida.js, client/public/ferramentas/mini-juridico/js/lib/ferr/banco-neon_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/mapa-rotas_html.js, client/public/ferramentas/mini-juridico/js/lib/nuvem-neon.js, client/public/ferramentas/mini-juridico/js/lib/segredos.js ⭐, client/public/ferramentas/mini-juridico/js/nuvem-embutida.js ⭐, client/public/ferramentas/mini-sk/js/04-conta.js, client/public/ferramentas/mini-sk/js/87-banco.js ⭐, client/public/ferramentas/mini-sk/js/87b-esquema.js, client/public/ferramentas/mini-sk/js/87e-ligar.js, client/public/ferramentas/mini-sk/js/88-inventario.js, client/public/ferramentas/mini-sk/js/89-config.js, client/public/ferramentas/mini-sk/js/96c-preparar.js, client/public/ferramentas/mini-sk/js/97-analise.js, client/public/ferramentas/mini-sk/js/97d-faxina.js, client/public/ferramentas/mini-sk/js/lib/ferr-embutidas.js ⭐, client/public/ferramentas/mini-sk/js/lib/plano-core.js ⭐, client/public/ferramentas/mini-sk/js/lib/suas/faxina.js, client/public/ferramentas/mini-sk/js/lib/suas/laboratorio.js, client/public/ferramentas/mini-sk/js/lib/suas/organizador.js, client/public/ferramentas/mini-sk/js/lib/tabelas-apps-sql.js, client/public/ferramentas/montador-receita.html, client/public/ferramentas/sk-mapa.html, client/public/ferramentas/testador-apis.html, client/src/pages/configuracoes.tsx, client/src/pages/legal-assistant.tsx ⭐, client/src/pages/playground.tsx, drizzle.config.ts, server/routes/status.ts, shared/db.ts
- **⚖️ DJEN/CNJ/tribunal**: client/404.html ⭐, client/index.html, client/public/ferramentas/cacabug/ferramentas/oficina-v4.js, client/public/ferramentas/cacabug/ferramentas/raiox.js, client/public/ferramentas/cacabug/ferramentas/testar-ia.js, client/public/ferramentas/cacabug/js/60-comparar.js, client/public/ferramentas/calculadora-sentenca.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98x-raiox.js, client/public/ferramentas/laboratorio-sk/ferramentas/navegador-sk/js/50-guardar.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/testar-ia.html ⭐, client/public/ferramentas/meu-chat/js/lib/ferramentas-montadas.js, client/public/ferramentas/mini-juridico/ferramentas/calculadora-sentenca.html, client/public/ferramentas/mini-juridico/ferramentas/comunicacoes.html, client/public/ferramentas/mini-juridico/ferramentas/datajud.html, client/public/ferramentas/mini-juridico/ferramentas/extrator-juridico.html, client/public/ferramentas/mini-juridico/ferramentas/limpador.html, client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/50-guardar.js, client/public/ferramentas/mini-juridico/ferramentas/token-pdpj.html, client/public/ferramentas/mini-juridico/js/19-bd.js, client/public/ferramentas/mini-juridico/js/70-ferramentas.js ⭐, client/public/ferramentas/mini-juridico/js/lib/ferr/calculadora-sentenca_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/comunicacoes_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/datajud_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/extrator-juridico_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/limpador_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/navegador-sk.js, client/public/ferramentas/mini-juridico/js/lib/ferr/token-pdpj_html.js, client/public/ferramentas/mini-juridico/netlify/functions/datajud.js, client/public/ferramentas/mini-sk/js/88-inventario.js, client/public/ferramentas/mini-sk/js/89-config.js, client/public/ferramentas/verificador-citacoes.html, client/public/plano-b.js, client/public/sk-porteiro.js, client/service-worker.js, client/src/pages/admin.tsx, client/src/pages/comunicacoes-cnj.tsx, client/src/pages/configuracoes.tsx, client/src/pages/consulta-processual.tsx, client/src/pages/jurisprudencia.tsx, client/src/pages/legal-assistant.tsx ⭐, client/src/pages/painel-processos.tsx, client/src/pages/pje.tsx, client/src/pages/robo-djen.tsx, server/local-config.ts, server/routes/compat.ts, server/routes/extra.ts, server/routes/integracoes.ts, server/routes/jurisprudencia.ts, server/routes/pje.ts, server/routes/settings.ts, server/routes/status.ts, service-worker.js ⭐
- **💾 Salva no aparelho**: client/404.html ⭐, client/index.html, client/public/ferramentas/ai-studio/index.html ⭐, client/public/ferramentas/ai-studio/js/ais-tudo.js ⭐, client/public/ferramentas/ai-studio/js/conversa-celular.js ⭐, client/public/ferramentas/ai-studio/js/economico.js ⭐, client/public/ferramentas/ai-studio/js/ferramentas-extras.js ⭐, client/public/ferramentas/ai-studio/js/github-projeto.js ⭐, client/public/ferramentas/ai-studio/js/modo-juridico.js ⭐, client/public/ferramentas/ai-studio/js/pacotes.js ⭐, client/public/ferramentas/ai-studio/js/partes-juntar.js ⭐, client/public/ferramentas/ai-studio/js/pc-extras.js ⭐, client/public/ferramentas/ai-studio/js/previa-viva.js ⭐, client/public/ferramentas/ai-studio/js/receitas-guardar.js ⭐, client/public/ferramentas/ai-studio/js/receitas.js ⭐, client/public/ferramentas/ai-studio/js/saldo-comum.js, client/public/ferramentas/ai-studio/js/sk-repo.js ⭐, client/public/ferramentas/ai-studio/js/tela-compacta.js ⭐, client/public/ferramentas/ai-studio/js/terminal-chat.js ⭐, client/public/ferramentas/ai-studio/js/terminal-claro.js ⭐, client/public/ferramentas/ai-studio/js/voz-conversa.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/index.html, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/ais-tudo.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/conversa-celular.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/economico.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/ferramentas-extras.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/github-projeto.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/modo-juridico.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/pacotes.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/partes-juntar.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/pc-extras.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/previa-viva.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/receitas-guardar.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/receitas.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/saldo-comum.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/sk-repo.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/tela-compacta.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/terminal-chat.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/terminal-claro.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/voz-conversa.js, client/public/ferramentas/cacabug/ferramentas/analisador-corretor.js, client/public/ferramentas/cacabug/ferramentas/backup-pc.js, client/public/ferramentas/cacabug/ferramentas/banco-neon.js, client/public/ferramentas/cacabug/ferramentas/catalogador.js, client/public/ferramentas/cacabug/ferramentas/cesta-ideias.js, client/public/ferramentas/cacabug/ferramentas/chaves.js, client/public/ferramentas/cacabug/ferramentas/cirurgiao-juridico.js, client/public/ferramentas/cacabug/ferramentas/cirurgiao.js, client/public/ferramentas/cacabug/ferramentas/colador-links.js, client/public/ferramentas/cacabug/ferramentas/colecionador-comandos.js, client/public/ferramentas/cacabug/ferramentas/colecionador-receitas.js, client/public/ferramentas/cacabug/ferramentas/debug-visual.js, client/public/ferramentas/cacabug/ferramentas/extrator-regras.js, client/public/ferramentas/cacabug/ferramentas/faxina-sk.js ⭐, client/public/ferramentas/cacabug/ferramentas/imagem.js, client/public/ferramentas/cacabug/ferramentas/juntar-mds.js, client/public/ferramentas/cacabug/ferramentas/laboratorio-html.js ⭐, client/public/ferramentas/cacabug/ferramentas/mapa-rotas.js, client/public/ferramentas/cacabug/ferramentas/meu-caminho.js, client/public/ferramentas/cacabug/ferramentas/montador-universal.js, client/public/ferramentas/cacabug/ferramentas/montador.js, client/public/ferramentas/cacabug/ferramentas/oficina-v4.js, client/public/ferramentas/cacabug/ferramentas/playground.js, client/public/ferramentas/cacabug/ferramentas/porteiro.js, client/public/ferramentas/cacabug/ferramentas/projeto-lab.js, client/public/ferramentas/cacabug/ferramentas/pwa.js, client/public/ferramentas/cacabug/ferramentas/raiox-projetos.js, client/public/ferramentas/cacabug/ferramentas/recorta-monta.js, client/public/ferramentas/cacabug/ferramentas/sk-mapa.js ⭐, client/public/ferramentas/cacabug/ferramentas/testar-ia.js, client/public/ferramentas/cacabug/ferramentas/triagem.js, client/public/ferramentas/cacabug/ferramentas/um-por-um.js, client/public/ferramentas/cacabug/ferramentas/um-por-um/index.html ⭐, client/public/ferramentas/cacabug/ferramentas/virar-app.js, client/public/ferramentas/cacabug/index.html, client/public/ferramentas/cacabug/js/00-core.js ⭐, client/public/ferramentas/cacabug/js/60-comparar.js, client/public/ferramentas/cacabug/js/80-terminal.js ⭐, client/public/ferramentas/cacabug/js/janela-pc.js ⭐, client/public/ferramentas/cacabug/js/lib/chat-oficial.js, client/public/ferramentas/cacabug/js/lib/organizar-core.js, client/public/ferramentas/cacabug/js/lib/sk-repo.js, client/public/ferramentas/cacabug/js/tema.js, client/public/ferramentas/calculadora-sentenca.html, client/public/ferramentas/colador.html, client/public/ferramentas/colecionador-receitas.html ⭐, client/public/ferramentas/colecionador.html, client/public/ferramentas/comparador-versoes.html, client/public/ferramentas/comparador.html, client/public/ferramentas/juntador.html, client/public/ferramentas/kit-receitas.html, client/public/ferramentas/laboratorio-sk/ferramentas/backup-pc.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/banco-neon.html, client/public/ferramentas/laboratorio-sk/ferramentas/chat-leve.html, client/public/ferramentas/laboratorio-sk/ferramentas/colador-links.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/colecionador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/comparador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/conversor-imagem.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/dashboard-projeto.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/debug-visual.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/desmontador-backup.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/desmontador-codigo.html, client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/index.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/00-base.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/faxina-projetos.html, client/public/ferramentas/laboratorio-sk/ferramentas/faxina-sk.html, client/public/ferramentas/laboratorio-sk/ferramentas/gerar-apk-eas.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/iara-mapeador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-html.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/arrumador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/colador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/dissecador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/dividir-juntar.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/faxina.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/iara-suite.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/juntador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/index.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/00-casca.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/09-integracao.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/17-lab-termux.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/18-lab-desmontar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/mapeador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/meu-projeto.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/montador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/numerador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/picotador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/preparador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/projeto-lab.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/replicador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/index.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/10-banco.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/30-analise.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/75-memoria.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/80-terminal.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/94-lab-desmontar.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/95-fatiador.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/97-brincar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98-combinar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98z-navegar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/sk-repo.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/tema.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio.html, client/public/ferramentas/laboratorio-sk/ferramentas/medidor-imagem.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/meu-caminho.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/monta-projeto.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/montador-universal.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/navegador-sk/index.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/navegador-sk/js/00-base.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/organizador-codigos.html, client/public/ferramentas/laboratorio-sk/ferramentas/preparar-prints.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/pwa-builder.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/raio-x-zip.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/testador-apis.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/testar-ia.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/validador-api.html ⭐, client/public/ferramentas/laboratorio-sk/index.html, client/public/ferramentas/laboratorio.html, client/public/ferramentas/meu-chat/index.html, client/public/ferramentas/meu-chat/js/00-base.js, client/public/ferramentas/meu-chat/js/10-banco.js, client/public/ferramentas/meu-chat/js/11-online.js, client/public/ferramentas/meu-chat/js/12-nuvem.js ⭐, client/public/ferramentas/meu-chat/js/14-entrada.js, client/public/ferramentas/meu-chat/js/33-contextos.js, client/public/ferramentas/meu-chat/js/35-jeito.js, client/public/ferramentas/meu-chat/js/89r-receitas.js, client/public/ferramentas/meu-chat/js/90-backup.js, client/public/ferramentas/meu-chat/js/janela-pc.js, client/public/ferramentas/meu-chat/js/lib/ferramentas-montadas.js, client/public/ferramentas/meu-chat/js/lib/playground-replit.js ⭐, client/public/ferramentas/meu-chat/js/lib/previa-viva.js, client/public/ferramentas/meu-chat/js/lib/saldo-comum.js, client/public/ferramentas/meu-chat/js/lib/voz-conversa.js, client/public/ferramentas/mini-juridico/ferramentas/banco-neon.html, client/public/ferramentas/mini-juridico/ferramentas/calculadora-sentenca.html, client/public/ferramentas/mini-juridico/ferramentas/colador.html, client/public/ferramentas/mini-juridico/ferramentas/comunicacoes.html, client/public/ferramentas/mini-juridico/ferramentas/conversor-indices.html, client/public/ferramentas/mini-juridico/ferramentas/datajud.html, client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/index.html, client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/00-base.js, client/public/ferramentas/mini-juridico/ferramentas/extrator-juridico.html, client/public/ferramentas/mini-juridico/ferramentas/extrator-regras.html ⭐, client/public/ferramentas/mini-juridico/ferramentas/extrator.html, client/public/ferramentas/mini-juridico/ferramentas/gerenciador-chaves.html ⭐, client/public/ferramentas/mini-juridico/ferramentas/leitor-md.html ⭐, client/public/ferramentas/mini-juridico/ferramentas/limpador.html, client/public/ferramentas/mini-juridico/ferramentas/mapa-rotas.html ⭐, client/public/ferramentas/mini-juridico/ferramentas/montador-padroes.html, client/public/ferramentas/mini-juridico/ferramentas/montador.html, client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/index.html, client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/00-base.js, client/public/ferramentas/mini-juridico/ferramentas/perito.html, client/public/ferramentas/mini-juridico/ferramentas/testar-ia.html, client/public/ferramentas/mini-juridico/ferramentas/token-pdpj.html, client/public/ferramentas/mini-juridico/ferramentas/transcrever.html, client/public/ferramentas/mini-juridico/ferramentas/um-por-um.html, client/public/ferramentas/mini-juridico/index.html, client/public/ferramentas/mini-juridico/js/00-core.js, client/public/ferramentas/mini-juridico/js/02-tema.js, client/public/ferramentas/mini-juridico/js/12-online.js, client/public/ferramentas/mini-juridico/js/13-nuvem.js, client/public/ferramentas/mini-juridico/js/14-entrada.js, client/public/ferramentas/mini-juridico/js/20-processar.js, client/public/ferramentas/mini-juridico/js/45-clientes.js, client/public/ferramentas/mini-juridico/js/50-documentos.js, client/public/ferramentas/mini-juridico/js/56-restaurar.js, client/public/ferramentas/mini-juridico/js/70-ferramentas.js ⭐, client/public/ferramentas/mini-juridico/js/72-terminal-pc.js, client/public/ferramentas/mini-juridico/js/80-config.js ⭐, client/public/ferramentas/mini-juridico/js/conta-neon-embutida.js, client/public/ferramentas/mini-juridico/js/janela-pc.js, client/public/ferramentas/mini-juridico/js/lib/conta-neon.js, client/public/ferramentas/mini-juridico/js/lib/ferr/banco-neon_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/calculadora-sentenca_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/colador_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/comunicacoes_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/conversor-indices_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/datajud_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/estudio-historias.js, client/public/ferramentas/mini-juridico/js/lib/ferr/extrator_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/extrator-juridico_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/gerenciador-chaves_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/limpador_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/mapa-rotas_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/montador_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/montador-padroes_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/navegador-sk.js, client/public/ferramentas/mini-juridico/js/lib/ferr/token-pdpj_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/transcrever_html.js, client/public/ferramentas/mini-juridico/js/lib/playground-replit.js, client/public/ferramentas/mini-juridico/js/lib/previa-viva.js, client/public/ferramentas/mini-juridico/js/lib/receitas-guardar.js, client/public/ferramentas/mini-juridico/js/lib/saldo-comum.js, client/public/ferramentas/mini-juridico/js/lib/sk-backup.js ⭐, client/public/ferramentas/mini-juridico/js/tema.js, client/public/ferramentas/mini-sk/index.html, client/public/ferramentas/mini-sk/js/00-core.js, client/public/ferramentas/mini-sk/js/04-conta.js, client/public/ferramentas/mini-sk/js/10-fs.js, client/public/ferramentas/mini-sk/js/60-preview.js, client/public/ferramentas/mini-sk/js/80-ai.js, client/public/ferramentas/mini-sk/js/85-checkpoints.js, client/public/ferramentas/mini-sk/js/87-banco.js ⭐, client/public/ferramentas/mini-sk/js/87b-esquema.js, client/public/ferramentas/mini-sk/js/87e-ligar.js, client/public/ferramentas/mini-sk/js/87f-cofre-gh.js, client/public/ferramentas/mini-sk/js/88-inventario.js, client/public/ferramentas/mini-sk/js/89-config.js, client/public/ferramentas/mini-sk/js/91c-projetos-gh.js, client/public/ferramentas/mini-sk/js/92-playground.js, client/public/ferramentas/mini-sk/js/95-pwa.js, client/public/ferramentas/mini-sk/js/96d-exe-minisk.js, client/public/ferramentas/mini-sk/js/97-analise.js, client/public/ferramentas/mini-sk/js/97h-tela-e-duvidas.js, client/public/ferramentas/mini-sk/js/98-api.js, client/public/ferramentas/mini-sk/js/98b-rotas.js, client/public/ferramentas/mini-sk/js/98f-simular.js, client/public/ferramentas/mini-sk/js/98g-tudo.js, client/public/ferramentas/mini-sk/js/98j-banco-playground.js, client/public/ferramentas/mini-sk/js/99-app.js, client/public/ferramentas/mini-sk/js/99b-ia-flutuante.js, client/public/ferramentas/mini-sk/js/99c-criar-com-ia.js, client/public/ferramentas/mini-sk/js/lib/banco-kit.js, client/public/ferramentas/mini-sk/js/lib/ferr-embutidas.js ⭐, client/public/ferramentas/mini-sk/js/lib/junto-app-src.js, client/public/ferramentas/mini-sk/js/lib/lab/30-analise.js, client/public/ferramentas/mini-sk/js/lib/receita-core.js, client/public/ferramentas/mini-sk/js/lib/receitas-guardar.js, client/public/ferramentas/mini-sk/js/lib/saldo-comum.js ⭐, client/public/ferramentas/mini-sk/js/lib/sk-backup.js, client/public/ferramentas/mini-sk/js/lib/sk-banco-src.js, client/public/ferramentas/mini-sk/js/lib/sk-banco.js, client/public/ferramentas/mini-sk/js/lib/suas/comparador.js, client/public/ferramentas/mini-sk/js/lib/suas/faxina.js, client/public/ferramentas/mini-sk/js/lib/suas/laboratorio.js, client/public/ferramentas/mini-sk/js/lib/voz-conversa.js ⭐, client/public/ferramentas/mini-sk/js/tema.js ⭐, client/public/ferramentas/montador-receita.html, client/public/ferramentas/montador-sk.html ⭐, client/public/ferramentas/montador-universal.html, client/public/ferramentas/organizador.html, client/public/ferramentas/sk-mapa.html, client/public/ferramentas/testador-apis.html, client/public/ferramentas/um-por-um/index.html, client/public/ferramentas/um-por-um/js/00-base.js, client/public/ferramentas/um-por-um/js/10-projeto.js ⭐, client/public/ferramentas/um-por-um/js/40-ia.js, client/public/ferramentas/um-por-um/js/45-rascunho.js, client/public/ferramentas/um-por-um/js/46-molde.js, client/public/ferramentas/um-por-um/js/47-nuvem.js, client/public/ferramentas/um-por-um/js/48-anexar.js, client/public/ferramentas/um-por-um/js/50-converter.js, client/public/ferramentas/um-por-um/js/55-previa-viva.js, client/public/ferramentas/um-por-um/js/56-testar.js, client/public/ferramentas/um-por-um/js/58-receitas.js, client/public/ferramentas/um-por-um/js/58b-playground.js, client/public/ferramentas/um-por-um/js/59-salvar.js, client/public/ferramentas/um-por-um/js/70-terminal.js, client/public/ferramentas/um-por-um/js/99-app.js, client/public/ferramentas/um-por-um/js/lib/playground-replit.js, client/public/ferramentas/um-por-um/js/lib/previa-viva.js, client/public/ferramentas/verificador-citacoes.html, client/public/ferramentas/virar-app.html ⭐, client/public/medidor.js, client/public/ollama.html, client/public/plano-b.js, client/public/sk-backup.js, client/public/sk-porteiro.js, client/src/components/chave-ajuda.tsx, client/src/components/minhas-ias.tsx, client/src/components/ollama-card.tsx, client/src/components/pwa-install.tsx, client/src/components/theme-provider.tsx, client/src/lib/chaves.ts, client/src/lib/sync-storage.ts, client/src/main.tsx, client/src/pages/codigo.tsx, client/src/pages/colaborativo.tsx, client/src/pages/configuracoes.tsx, client/src/pages/consulta-pdpj.tsx, client/src/pages/consulta-processual.tsx, client/src/pages/escritorio.tsx, client/src/pages/filtrador.tsx, client/src/pages/jurisprudencia.tsx, client/src/pages/legal-assistant.tsx ⭐, client/src/pages/painel-processos.tsx, client/src/pages/playground.tsx, client/src/pages/templates-juridicos.tsx, client/src/pages/token-generator.tsx, index.html
- **📲 Instalável (PWA)**: client/404.html ⭐, client/index.html, client/public/ferramentas/ai-studio/index.html ⭐, client/public/ferramentas/ai-studio/js/receitas-prontas.js ⭐, client/public/ferramentas/cacabug/ferramentas/ai-studio/index.html, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/receitas-prontas.js, client/public/ferramentas/cacabug/ferramentas/analisador-universal.js, client/public/ferramentas/cacabug/ferramentas/catalogador.js, client/public/ferramentas/cacabug/ferramentas/cesta-ideias.js, client/public/ferramentas/cacabug/ferramentas/colador-links.js, client/public/ferramentas/cacabug/ferramentas/destravar-html.js, client/public/ferramentas/cacabug/ferramentas/dividir-juntar.js, client/public/ferramentas/cacabug/ferramentas/faxina-sk.js ⭐, client/public/ferramentas/cacabug/ferramentas/laboratorio-html.js ⭐, client/public/ferramentas/cacabug/ferramentas/pwa-builder.js, client/public/ferramentas/cacabug/ferramentas/sk-mapa.js ⭐, client/public/ferramentas/cacabug/ferramentas/um-por-um/index.html ⭐, client/public/ferramentas/cacabug/ferramentas/virar-app.js, client/public/ferramentas/cacabug/index.html, client/public/ferramentas/cacabug/js/30-projeto.js, client/public/ferramentas/cacabug/js/47-abrir-github.js, client/public/ferramentas/cacabug/js/60-comparar.js, client/public/ferramentas/cacabug/js/lib/kits-embutidos.js, client/public/ferramentas/cacabug/js/lib/organizar-core.js, client/public/ferramentas/calculadora-sentenca.html, client/public/ferramentas/colador.html, client/public/ferramentas/colecionador-receitas.html ⭐, client/public/ferramentas/colecionador.html, client/public/ferramentas/comparador-versoes.html, client/public/ferramentas/comparador.html, client/public/ferramentas/juntador.html, client/public/ferramentas/kit-receitas.html, client/public/ferramentas/laboratorio-sk/ferramentas/backup-pc.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/banco-neon.html, client/public/ferramentas/laboratorio-sk/ferramentas/chat-leve.html, client/public/ferramentas/laboratorio-sk/ferramentas/colador-links.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/colecionador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/comparador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/conversor-imagem.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/dashboard-projeto.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/debug-visual.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/desmontador-backup.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/desmontador-codigo.html, client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/index.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/90-inicio.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/sw.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/faxina-projetos.html, client/public/ferramentas/laboratorio-sk/ferramentas/faxina-sk.html, client/public/ferramentas/laboratorio-sk/ferramentas/gerar-apk-eas.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/iara-mapeador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-html.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/arrumador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/colador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/dissecador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/dividir-juntar.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/faxina.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/iara-suite.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/juntador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/index.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/mapeador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/meu-projeto.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/montador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/numerador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/picotador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/preparador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/projeto-lab.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/replicador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/index.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio.html, client/public/ferramentas/laboratorio-sk/ferramentas/medidor-imagem.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/meu-caminho.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/monta-projeto.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/montador-universal.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/navegador-sk/index.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/navegador-sk/js/90-inicio.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/navegador-sk/sw.js, client/public/ferramentas/laboratorio-sk/ferramentas/organizador-codigos.html, client/public/ferramentas/laboratorio-sk/ferramentas/preparar-prints.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/pwa-builder.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/raio-x-zip.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/testador-apis.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/testar-ia.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/validador-api.html ⭐, client/public/ferramentas/laboratorio-sk/index.html, client/public/ferramentas/laboratorio.html, client/public/ferramentas/meu-chat/index.html, client/public/ferramentas/meu-chat/js/41-pronto.js, client/public/ferramentas/meu-chat/js/99-app.js, client/public/ferramentas/meu-chat/js/lib/ferramentas-montadas.js, client/public/ferramentas/meu-chat/sw.js, client/public/ferramentas/mini-juridico/ferramentas/banco-neon.html, client/public/ferramentas/mini-juridico/ferramentas/calculadora-sentenca.html, client/public/ferramentas/mini-juridico/ferramentas/colador.html, client/public/ferramentas/mini-juridico/ferramentas/comunicacoes.html, client/public/ferramentas/mini-juridico/ferramentas/conversor-indices.html, client/public/ferramentas/mini-juridico/ferramentas/datajud.html, client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/index.html, client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/90-inicio.js, client/public/ferramentas/mini-juridico/ferramentas/extrator-juridico.html, client/public/ferramentas/mini-juridico/ferramentas/extrator-regras.html ⭐, client/public/ferramentas/mini-juridico/ferramentas/extrator.html, client/public/ferramentas/mini-juridico/ferramentas/gerenciador-chaves.html ⭐, client/public/ferramentas/mini-juridico/ferramentas/leitor-md.html ⭐, client/public/ferramentas/mini-juridico/ferramentas/limpador.html, client/public/ferramentas/mini-juridico/ferramentas/mapa-rotas.html ⭐, client/public/ferramentas/mini-juridico/ferramentas/montador-padroes.html, client/public/ferramentas/mini-juridico/ferramentas/montador.html, client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/index.html, client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/90-inicio.js, client/public/ferramentas/mini-juridico/ferramentas/perito.html, client/public/ferramentas/mini-juridico/ferramentas/testar-ia.html, client/public/ferramentas/mini-juridico/ferramentas/token-pdpj.html, client/public/ferramentas/mini-juridico/ferramentas/transcrever.html, client/public/ferramentas/mini-juridico/ferramentas/um-por-um.html, client/public/ferramentas/mini-juridico/index.html, client/public/ferramentas/mini-juridico/js/99-app.js, client/public/ferramentas/mini-juridico/js/lib/conta-neon.js, client/public/ferramentas/mini-juridico/js/lib/ferr/colador_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/estudio-historias.js, client/public/ferramentas/mini-juridico/js/lib/ferr/extrator_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/navegador-sk.js, client/public/ferramentas/mini-juridico/js/lib/receitas-prontas.js, client/public/ferramentas/mini-juridico/sw.js, client/public/ferramentas/mini-sk/index.html, client/public/ferramentas/mini-sk/js/81b-pronto.js, client/public/ferramentas/mini-sk/js/86b-node.js, client/public/ferramentas/mini-sk/js/88-inventario.js, client/public/ferramentas/mini-sk/js/89b-cacador.js, client/public/ferramentas/mini-sk/js/91b-publicar.js, client/public/ferramentas/mini-sk/js/95-pwa.js, client/public/ferramentas/mini-sk/js/98f-simular.js, client/public/ferramentas/mini-sk/js/98g-tudo.js, client/public/ferramentas/mini-sk/js/98k-versao-pronta.js, client/public/ferramentas/mini-sk/js/98l-juntar.js, client/public/ferramentas/mini-sk/js/99-app.js, client/public/ferramentas/mini-sk/js/lib/ferr-embutidas.js ⭐, client/public/ferramentas/mini-sk/js/lib/receitas-prontas.js, client/public/ferramentas/mini-sk/js/lib/suas/faxina.js, client/public/ferramentas/mini-sk/js/lib/suas/laboratorio.js, client/public/ferramentas/mini-sk/js/lib/suas/organizador.js, client/public/ferramentas/montador-receita.html, client/public/ferramentas/montador-sk.html ⭐, client/public/ferramentas/montador-universal.html, client/public/ferramentas/organizador.html, client/public/ferramentas/sk-mapa.html, client/public/ferramentas/testador-apis.html, client/public/ferramentas/um-por-um/index.html, client/public/ferramentas/verificador-citacoes.html, client/public/ferramentas/virar-app.html ⭐, client/public/ollama.html, client/public/sw.js, client/service-worker.js, client/src/pages/jurisprudencia.tsx, client/src/pages/legal-assistant.tsx ⭐, index.html, service-worker.js ⭐
- **🤖 IA**: client/public/ferramentas/ai-studio/index.html ⭐, client/public/ferramentas/ai-studio/js/receitas-prontas.js ⭐, client/public/ferramentas/ai-studio/js/saldo-comum.js, client/public/ferramentas/ai-studio/js/voz-conversa.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/index.html, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/receitas-prontas.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/saldo-comum.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/voz-conversa.js, client/public/ferramentas/cacabug/ferramentas/analisador-corretor.js, client/public/ferramentas/cacabug/ferramentas/chaves.js, client/public/ferramentas/cacabug/ferramentas/cirurgiao.js, client/public/ferramentas/cacabug/ferramentas/laboratorio-html.js ⭐, client/public/ferramentas/cacabug/ferramentas/meu-caminho.js, client/public/ferramentas/cacabug/ferramentas/playground.js, client/public/ferramentas/cacabug/ferramentas/porteiro.js, client/public/ferramentas/cacabug/ferramentas/procurar.js, client/public/ferramentas/cacabug/ferramentas/projeto-lab.js, client/public/ferramentas/cacabug/ferramentas/sk-mapa.js ⭐, client/public/ferramentas/cacabug/ferramentas/testar-ia.js, client/public/ferramentas/cacabug/ferramentas/um-por-um.js, client/public/ferramentas/cacabug/ferramentas/um-por-um/index.html ⭐, client/public/ferramentas/cacabug/js/lib/chat-oficial.js, client/public/ferramentas/laboratorio-sk/ferramentas/chat-leve.html, client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/index.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/10-ia.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/44-voz-ia.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/52-imagens-ia.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/70-config.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-html.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/iara-suite.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/projeto-lab.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/replicador.html, client/public/ferramentas/laboratorio-sk/ferramentas/meu-caminho.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/testador-apis.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/testar-ia.html ⭐, client/public/ferramentas/meu-chat/js/20-provedores.js, client/public/ferramentas/meu-chat/js/lib/ferramentas-montadas.js, client/public/ferramentas/meu-chat/js/lib/saldo-comum.js, client/public/ferramentas/meu-chat/js/lib/voz-conversa.js, client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/index.html, client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/10-ia.js, client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/44-voz-ia.js, client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/52-imagens-ia.js, client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/70-config.js, client/public/ferramentas/mini-juridico/ferramentas/extrator-juridico.html, client/public/ferramentas/mini-juridico/ferramentas/gerenciador-chaves.html ⭐, client/public/ferramentas/mini-juridico/ferramentas/limpador.html, client/public/ferramentas/mini-juridico/ferramentas/testar-ia.html, client/public/ferramentas/mini-juridico/ferramentas/transcrever.html, client/public/ferramentas/mini-juridico/ferramentas/um-por-um.html, client/public/ferramentas/mini-juridico/js/10-ia.js, client/public/ferramentas/mini-juridico/js/12-voz.js ⭐, client/public/ferramentas/mini-juridico/js/80-config.js ⭐, client/public/ferramentas/mini-juridico/js/lib/ferr/estudio-historias.js, client/public/ferramentas/mini-juridico/js/lib/ferr/extrator-juridico_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/gerenciador-chaves_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/limpador_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/testar-ia_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/transcrever_html.js, client/public/ferramentas/mini-juridico/js/lib/receitas-prontas.js, client/public/ferramentas/mini-juridico/js/lib/saldo-comum.js, client/public/ferramentas/mini-sk/js/80-ai.js, client/public/ferramentas/mini-sk/js/88-inventario.js, client/public/ferramentas/mini-sk/js/89-config.js, client/public/ferramentas/mini-sk/js/98b-rotas.js, client/public/ferramentas/mini-sk/js/lib/ferr-embutidas.js ⭐, client/public/ferramentas/mini-sk/js/lib/receitas-prontas.js, client/public/ferramentas/mini-sk/js/lib/saldo-comum.js ⭐, client/public/ferramentas/mini-sk/js/lib/suas/laboratorio.js, client/public/ferramentas/mini-sk/js/lib/voz-conversa.js ⭐, client/public/ferramentas/sk-mapa.html, client/public/ferramentas/testador-apis.html, client/public/ferramentas/um-por-um/js/40-ia.js, client/public/plano-b.js, client/public/sk-porteiro.js, client/src/components/chave-ajuda.tsx, client/src/lib/chaves.ts, client/src/pages/codigo.tsx, client/src/pages/configuracoes.tsx, client/src/pages/legal-assistant.tsx ⭐, server/gemini-ponte.ts, server/local-config.ts, server/routes/ai.ts, server/routes/jurisprudencia.ts, server/routes/upload.ts, shared/modelos-ia.ts
- **🎤 Ditado**: client/public/ferramentas/ai-studio/index.html ⭐, client/public/ferramentas/ai-studio/js/voz-conversa.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/index.html, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/voz-conversa.js, client/public/ferramentas/cacabug/ferramentas/banco-neon.js, client/public/ferramentas/cacabug/ferramentas/catalogador.js, client/public/ferramentas/cacabug/ferramentas/cesta-ideias.js, client/public/ferramentas/cacabug/ferramentas/colecionador-comandos.js, client/public/ferramentas/cacabug/ferramentas/playground.js, client/public/ferramentas/cacabug/ferramentas/raiox.js, client/public/ferramentas/cacabug/ferramentas/sk-mapa.js ⭐, client/public/ferramentas/cacabug/ferramentas/um-por-um.js, client/public/ferramentas/cacabug/ferramentas/um-por-um/index.html ⭐, client/public/ferramentas/cacabug/js/60-comparar.js, client/public/ferramentas/cacabug/js/lib/chat-oficial.js, client/public/ferramentas/cacabug/js/lib/organizar-core.js, client/public/ferramentas/colecionador.html, client/public/ferramentas/laboratorio-sk/ferramentas/banco-neon.html, client/public/ferramentas/laboratorio-sk/ferramentas/chat-leve.html, client/public/ferramentas/laboratorio-sk/ferramentas/colecionador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/20-caso.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/18-lab-desmontar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/30-analise.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/94-lab-desmontar.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98-combinar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98x-raiox.js, client/public/ferramentas/laboratorio-sk/ferramentas/organizador-codigos.html, client/public/ferramentas/meu-chat/js/40-voz.js, client/public/ferramentas/meu-chat/js/lib/ferramentas-montadas.js, client/public/ferramentas/meu-chat/js/lib/voz-conversa.js, client/public/ferramentas/mini-juridico/ferramentas/banco-neon.html, client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/20-caso.js, client/public/ferramentas/mini-juridico/js/12-voz.js ⭐, client/public/ferramentas/mini-juridico/js/lib/ferr/banco-neon_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/estudio-historias.js, client/public/ferramentas/mini-sk/js/80-ai.js, client/public/ferramentas/mini-sk/js/83-voz.js, client/public/ferramentas/mini-sk/js/88-inventario.js, client/public/ferramentas/mini-sk/js/96-apk.js, client/public/ferramentas/mini-sk/js/96c-preparar.js, client/public/ferramentas/mini-sk/js/98f-simular.js, client/public/ferramentas/mini-sk/js/lib/ferr-embutidas.js ⭐, client/public/ferramentas/mini-sk/js/lib/lab/30-analise.js, client/public/ferramentas/mini-sk/js/lib/suas/organizador.js, client/public/ferramentas/mini-sk/js/lib/voz-conversa.js ⭐, client/public/ferramentas/sk-mapa.html, client/public/ferramentas/um-por-um/js/40-ia.js, client/src/lib/ouvir.ts, client/src/pages/codigo.tsx, client/src/pages/jurisprudencia.tsx, client/src/pages/legal-assistant.tsx ⭐
- **🗜 ZIP**: client/public/ferramentas/ai-studio/index.html ⭐, client/public/ferramentas/ai-studio/js/ais-tudo.js ⭐, client/public/ferramentas/ai-studio/js/editor-projeto.js ⭐, client/public/ferramentas/ai-studio/js/ferramentas-extras.js ⭐, client/public/ferramentas/ai-studio/js/github-projeto.js ⭐, client/public/ferramentas/ai-studio/js/juridico-motor.js ⭐, client/public/ferramentas/ai-studio/js/modo-juridico.js ⭐, client/public/ferramentas/ai-studio/js/receitas-prontas.js ⭐, client/public/ferramentas/ai-studio/js/receitas.js ⭐, client/public/ferramentas/ai-studio/js/rodar-projeto.js ⭐, client/public/ferramentas/cacabug/ferramentas/ai-studio/index.html, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/ais-tudo.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/editor-projeto.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/ferramentas-extras.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/github-projeto.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/juridico-motor.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/modo-juridico.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/receitas-prontas.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/receitas.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/rodar-projeto.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/lib/jszip.min.js, client/public/ferramentas/cacabug/ferramentas/analisador-corretor.js, client/public/ferramentas/cacabug/ferramentas/analisador-projeto.js, client/public/ferramentas/cacabug/ferramentas/analisador-universal.js, client/public/ferramentas/cacabug/ferramentas/caca-sql.js, client/public/ferramentas/cacabug/ferramentas/catalogador.js, client/public/ferramentas/cacabug/ferramentas/cesta-ideias.js, client/public/ferramentas/cacabug/ferramentas/cirurgiao-juridico.js, client/public/ferramentas/cacabug/ferramentas/cirurgiao.js, client/public/ferramentas/cacabug/ferramentas/colecionador-receitas.js, client/public/ferramentas/cacabug/ferramentas/comparador-versoes.js, client/public/ferramentas/cacabug/ferramentas/corretor-auto.js, client/public/ferramentas/cacabug/ferramentas/dashboard-projeto.js, client/public/ferramentas/cacabug/ferramentas/debug-visual.js, client/public/ferramentas/cacabug/ferramentas/dependencias.js, client/public/ferramentas/cacabug/ferramentas/desembrulhar.js, client/public/ferramentas/cacabug/ferramentas/destravar-html.js, client/public/ferramentas/cacabug/ferramentas/dissecador.js, client/public/ferramentas/cacabug/ferramentas/dividir-juntar.js, client/public/ferramentas/cacabug/ferramentas/extrator-regras.js, client/public/ferramentas/cacabug/ferramentas/faxina-sk.js ⭐, client/public/ferramentas/cacabug/ferramentas/gerador-eas.js, client/public/ferramentas/cacabug/ferramentas/gerador-relatorio.js, client/public/ferramentas/cacabug/ferramentas/gerar-apk-eas.js, client/public/ferramentas/cacabug/ferramentas/iara-mapeador.js, client/public/ferramentas/cacabug/ferramentas/juntador-plus.js, client/public/ferramentas/cacabug/ferramentas/juntar-mds.js, client/public/ferramentas/cacabug/ferramentas/laboratorio-html.js ⭐, client/public/ferramentas/cacabug/ferramentas/leitor-md.js, client/public/ferramentas/cacabug/ferramentas/lib/jszip.min.js, client/public/ferramentas/cacabug/ferramentas/limpa-projeto.js, client/public/ferramentas/cacabug/ferramentas/mapa-rotas.js, client/public/ferramentas/cacabug/ferramentas/mapeador.js, client/public/ferramentas/cacabug/ferramentas/meu-caminho.js, client/public/ferramentas/cacabug/ferramentas/monta-projeto.js, client/public/ferramentas/cacabug/ferramentas/montador-universal.js, client/public/ferramentas/cacabug/ferramentas/montador.js, client/public/ferramentas/cacabug/ferramentas/oficina-v4.js, client/public/ferramentas/cacabug/ferramentas/porteiro.js, client/public/ferramentas/cacabug/ferramentas/preparador.js, client/public/ferramentas/cacabug/ferramentas/projeto-lab.js, client/public/ferramentas/cacabug/ferramentas/raio-x-pasta.js, client/public/ferramentas/cacabug/ferramentas/raiox-pacotes.js, client/public/ferramentas/cacabug/ferramentas/raiox-projetos.js, client/public/ferramentas/cacabug/ferramentas/raiox-zip.js, client/public/ferramentas/cacabug/ferramentas/raiox.js, client/public/ferramentas/cacabug/ferramentas/recorta-monta.js, client/public/ferramentas/cacabug/ferramentas/restaurador.js, client/public/ferramentas/cacabug/ferramentas/scanner-pro.js, client/public/ferramentas/cacabug/ferramentas/sem-chiclete.js, client/public/ferramentas/cacabug/ferramentas/sk-mapa.js ⭐, client/public/ferramentas/cacabug/ferramentas/triagem.js, client/public/ferramentas/cacabug/ferramentas/tsx-para-html.js, client/public/ferramentas/cacabug/ferramentas/um-por-um.js, client/public/ferramentas/cacabug/ferramentas/um-por-um/index.html ⭐, client/public/ferramentas/cacabug/ferramentas/validador-api.js, client/public/ferramentas/cacabug/ferramentas/virar-app.js, client/public/ferramentas/cacabug/js/20-zip.js, client/public/ferramentas/cacabug/js/30-projeto.js, client/public/ferramentas/cacabug/js/40-ferramentas.js, client/public/ferramentas/cacabug/js/45-organizar.js, client/public/ferramentas/cacabug/js/47-abrir-github.js, client/public/ferramentas/cacabug/js/48-repo.js, client/public/ferramentas/cacabug/js/50-relatorios.js, client/public/ferramentas/cacabug/js/60-comparar.js, client/public/ferramentas/cacabug/js/99-app.js ⭐, client/public/ferramentas/cacabug/js/lib/chat-oficial.js, client/public/ferramentas/cacabug/js/lib/organizar-core.js, client/public/ferramentas/cacabug/lib/jszip.min.js, client/public/ferramentas/colecionador-receitas.html ⭐, client/public/ferramentas/comparador-versoes.html, client/public/ferramentas/comparador.html, client/public/ferramentas/juntador.html, client/public/ferramentas/kit-receitas.html, client/public/ferramentas/laboratorio-sk/ferramentas/chat-leve.html, client/public/ferramentas/laboratorio-sk/ferramentas/comparador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/dashboard-projeto.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/debug-visual.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/desmontador-backup.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/desmontador-codigo.html, client/public/ferramentas/laboratorio-sk/ferramentas/faxina-projetos.html, client/public/ferramentas/laboratorio-sk/ferramentas/faxina-sk.html, client/public/ferramentas/laboratorio-sk/ferramentas/gerar-apk-eas.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/iara-mapeador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-html.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/arrumador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/dissecador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/dividir-juntar.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/faxina.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/iara-suite.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/juntador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/index.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/02-importar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/08-exportar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/12-lab-mapa.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/15-lab-comparar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/15a-tar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/18-lab-desmontar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/lib/jszip.min.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/mapeador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/meu-projeto.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/montador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/numerador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/picotador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/preparador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/projeto-lab.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/replicador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/index.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/20-importar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/30-analise.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/60-ferramentas.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/92-lab-mapa.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/94-lab-desmontar.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/95-fatiador.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/96-recuperar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/96e-editar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/96g-repo.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/97-brincar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98-combinar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98w-desembrulhar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98x-raiox.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98y-grupos.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/99-app.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/lib/jszip.min.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/lib/jszip.min.js, client/public/ferramentas/laboratorio-sk/ferramentas/meu-caminho.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/monta-projeto.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/montador-universal.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/organizador-codigos.html, client/public/ferramentas/laboratorio-sk/ferramentas/raio-x-zip.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/testador-apis.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/validador-api.html ⭐, client/public/ferramentas/lib/jszip.min.js, client/public/ferramentas/meu-chat/index.html, client/public/ferramentas/meu-chat/js/37-arquivos.js, client/public/ferramentas/meu-chat/js/39-qr.js, client/public/ferramentas/meu-chat/js/89-kits.js, client/public/ferramentas/meu-chat/js/91-restaurar.js, client/public/ferramentas/meu-chat/js/lib/ferramentas-montadas.js, client/public/ferramentas/meu-chat/js/lib/jszip.min.js, client/public/ferramentas/meu-chat/js/lib/playground-replit.js ⭐, client/public/ferramentas/meu-chat/sw.js, client/public/ferramentas/mini-juridico/ferramentas/extrator-regras.html ⭐, client/public/ferramentas/mini-juridico/ferramentas/extrator.html, client/public/ferramentas/mini-juridico/ferramentas/leitor-md.html ⭐, client/public/ferramentas/mini-juridico/ferramentas/lib/jszip.min.js, client/public/ferramentas/mini-juridico/ferramentas/mapa-rotas.html ⭐, client/public/ferramentas/mini-juridico/ferramentas/montador.html, client/public/ferramentas/mini-juridico/ferramentas/perito.html, client/public/ferramentas/mini-juridico/ferramentas/um-por-um.html, client/public/ferramentas/mini-juridico/index.html, client/public/ferramentas/mini-juridico/js/35-docx.js, client/public/ferramentas/mini-juridico/js/56-restaurar.js, client/public/ferramentas/mini-juridico/js/60-codigos.js, client/public/ferramentas/mini-juridico/js/70-ferramentas.js ⭐, client/public/ferramentas/mini-juridico/js/lib/ferr/extrator_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/extrator-regras_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/leitor-md_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/mapa-rotas_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/montador_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/perito_html.js, client/public/ferramentas/mini-juridico/js/lib/playground-replit.js, client/public/ferramentas/mini-juridico/js/lib/receitas-prontas.js, client/public/ferramentas/mini-juridico/js/lib/sk-backup.js ⭐, client/public/ferramentas/mini-juridico/lib/jszip.min.js, client/public/ferramentas/mini-juridico/sw.js, client/public/ferramentas/mini-sk/index.html, client/public/ferramentas/mini-sk/js/20-zip.js ⭐, client/public/ferramentas/mini-sk/js/50-tree.js, client/public/ferramentas/mini-sk/js/85-checkpoints.js, client/public/ferramentas/mini-sk/js/86-terminal.js, client/public/ferramentas/mini-sk/js/87b-esquema.js, client/public/ferramentas/mini-sk/js/87c-ferramentas.js, client/public/ferramentas/mini-sk/js/87d-ferr-projeto.js, client/public/ferramentas/mini-sk/js/88-inventario.js, client/public/ferramentas/mini-sk/js/92-playground.js, client/public/ferramentas/mini-sk/js/95-pwa.js, client/public/ferramentas/mini-sk/js/96-apk.js, client/public/ferramentas/mini-sk/js/96c-preparar.js, client/public/ferramentas/mini-sk/js/96d-exe-minisk.js, client/public/ferramentas/mini-sk/js/97-analise.js, client/public/ferramentas/mini-sk/js/97d-faxina.js, client/public/ferramentas/mini-sk/js/97f-faxina-pc.js, client/public/ferramentas/mini-sk/js/98c-montar.js, client/public/ferramentas/mini-sk/js/98g-tudo.js, client/public/ferramentas/mini-sk/js/98h-suas.js, client/public/ferramentas/mini-sk/js/98i-oficina.js, client/public/ferramentas/mini-sk/js/98k-versao-pronta.js, client/public/ferramentas/mini-sk/js/98l-juntar.js, client/public/ferramentas/mini-sk/js/99-app.js, client/public/ferramentas/mini-sk/js/lib/ferr-embutidas.js ⭐, client/public/ferramentas/mini-sk/js/lib/jszip.min.js, client/public/ferramentas/mini-sk/js/lib/lab/30-analise.js, client/public/ferramentas/mini-sk/js/lib/oficina-motor.js, client/public/ferramentas/mini-sk/js/lib/picotador/10-ler.js, client/public/ferramentas/mini-sk/js/lib/picotador/20-projetos.js, client/public/ferramentas/mini-sk/js/lib/picotador/30-mensagens.js, client/public/ferramentas/mini-sk/js/lib/receitas-prontas.js, client/public/ferramentas/mini-sk/js/lib/sk-backup.js, client/public/ferramentas/mini-sk/js/lib/suas/comparador.js, client/public/ferramentas/mini-sk/js/lib/suas/corretor.js, client/public/ferramentas/mini-sk/js/lib/suas/faxina.js, client/public/ferramentas/mini-sk/js/lib/suas/laboratorio.js, client/public/ferramentas/mini-sk/js/lib/suas/organizador.js, client/public/ferramentas/mini-sk/lib/jszip.min.js, client/public/ferramentas/montador-receita.html, client/public/ferramentas/montador-sk.html ⭐, client/public/ferramentas/montador-universal.html, client/public/ferramentas/sk-mapa.html, client/public/ferramentas/testador-apis.html, client/public/ferramentas/um-por-um/index.html, client/public/ferramentas/um-por-um/js/10-projeto.js ⭐, client/public/ferramentas/um-por-um/js/45-rascunho.js, client/public/ferramentas/um-por-um/js/46-molde.js, client/public/ferramentas/um-por-um/js/50-converter.js, client/public/ferramentas/um-por-um/js/57-kit.js, client/public/ferramentas/um-por-um/js/70-terminal.js, client/public/ferramentas/um-por-um/js/lib/jszip.min.js, client/public/ferramentas/um-por-um/js/lib/playground-replit.js, client/public/ferramentas/verificador-citacoes.html, client/public/ferramentas/virar-app.html ⭐, client/service-worker.js, server/routes/extra.ts, service-worker.js ⭐
- **📂 Abre arquivos**: client/public/ferramentas/ai-studio/index.html ⭐, client/public/ferramentas/ai-studio/js/modo-juridico.js ⭐, client/public/ferramentas/ai-studio/js/montar-app.js ⭐, client/public/ferramentas/ai-studio/js/receitas.js ⭐, client/public/ferramentas/ai-studio/js/rodar-projeto.js ⭐, client/public/ferramentas/ai-studio/js/voz-conversa.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/index.html, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/modo-juridico.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/montar-app.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/receitas.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/rodar-projeto.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/voz-conversa.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/lib/jszip.min.js, client/public/ferramentas/cacabug/ferramentas/analisador-universal.js, client/public/ferramentas/cacabug/ferramentas/catalogador.js, client/public/ferramentas/cacabug/ferramentas/cirurgiao.js, client/public/ferramentas/cacabug/ferramentas/comparador-versoes.js, client/public/ferramentas/cacabug/ferramentas/conversor-imagem.js, client/public/ferramentas/cacabug/ferramentas/destravar-html.js, client/public/ferramentas/cacabug/ferramentas/faxina-sk.js ⭐, client/public/ferramentas/cacabug/ferramentas/iara-mapeador.js, client/public/ferramentas/cacabug/ferramentas/imagem.js, client/public/ferramentas/cacabug/ferramentas/laboratorio-html.js ⭐, client/public/ferramentas/cacabug/ferramentas/leitor-backup.js ⭐, client/public/ferramentas/cacabug/ferramentas/leitor.js, client/public/ferramentas/cacabug/ferramentas/lib/jszip.min.js, client/public/ferramentas/cacabug/ferramentas/markdown.js, client/public/ferramentas/cacabug/ferramentas/montador-universal.js, client/public/ferramentas/cacabug/ferramentas/montador.js, client/public/ferramentas/cacabug/ferramentas/playground.js, client/public/ferramentas/cacabug/ferramentas/porteiro.js, client/public/ferramentas/cacabug/ferramentas/preparador.js, client/public/ferramentas/cacabug/ferramentas/preparar-prints.js, client/public/ferramentas/cacabug/ferramentas/raiox-pacotes.js, client/public/ferramentas/cacabug/ferramentas/raiox.js, client/public/ferramentas/cacabug/ferramentas/restaurador.js, client/public/ferramentas/cacabug/ferramentas/sk-mapa.js ⭐, client/public/ferramentas/cacabug/ferramentas/um-por-um.js, client/public/ferramentas/cacabug/ferramentas/um-por-um/index.html ⭐, client/public/ferramentas/cacabug/ferramentas/virar-app.js, client/public/ferramentas/cacabug/index.html, client/public/ferramentas/cacabug/js/00-core.js ⭐, client/public/ferramentas/cacabug/js/70-ia.js ⭐, client/public/ferramentas/cacabug/js/lib/chat-oficial.js, client/public/ferramentas/cacabug/lib/jszip.min.js, client/public/ferramentas/calculadora-sentenca.html, client/public/ferramentas/colador.html, client/public/ferramentas/colecionador-receitas.html ⭐, client/public/ferramentas/colecionador.html, client/public/ferramentas/comparador-versoes.html, client/public/ferramentas/comparador.html, client/public/ferramentas/juntador.html, client/public/ferramentas/kit-receitas.html, client/public/ferramentas/laboratorio-sk/ferramentas/chat-leve.html, client/public/ferramentas/laboratorio-sk/ferramentas/colador-links.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/colecionador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/comparador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/conversor-imagem.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/dashboard-projeto.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/debug-visual.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/desmontador-backup.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/desmontador-codigo.html, client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/index.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/faxina-projetos.html, client/public/ferramentas/laboratorio-sk/ferramentas/faxina-sk.html, client/public/ferramentas/laboratorio-sk/ferramentas/gerar-apk-eas.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/iara-mapeador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-html.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/arrumador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/colador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/dissecador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/dividir-juntar.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/faxina.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/iara-suite.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/juntador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/index.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/08-exportar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/15-lab-comparar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/18-lab-desmontar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/lib/jszip.min.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/mapeador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/meu-projeto.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/montador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/numerador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/picotador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/preparador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/projeto-lab.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/replicador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/index.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/30-analise.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/75-memoria.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/94-lab-desmontar.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/95-fatiador.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/96-recuperar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/97-brincar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98-combinar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98w-desembrulhar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98x-raiox.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98y-grupos.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/lib/jszip.min.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio.html, client/public/ferramentas/laboratorio-sk/ferramentas/lib/jszip.min.js, client/public/ferramentas/laboratorio-sk/ferramentas/medidor-imagem.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/meu-caminho.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/monta-projeto.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/montador-universal.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/organizador-codigos.html, client/public/ferramentas/laboratorio-sk/ferramentas/preparar-prints.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/raio-x-zip.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/testador-apis.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/validador-api.html ⭐, client/public/ferramentas/laboratorio-sk/index.html, client/public/ferramentas/laboratorio.html, client/public/ferramentas/lib/jszip.min.js, client/public/ferramentas/meu-chat/index.html, client/public/ferramentas/meu-chat/js/33-contextos.js, client/public/ferramentas/meu-chat/js/39-qr.js, client/public/ferramentas/meu-chat/js/87-cofre.js, client/public/ferramentas/meu-chat/js/88-repo-terminal.js, client/public/ferramentas/meu-chat/js/89r-receitas.js, client/public/ferramentas/meu-chat/js/lib/ferramentas-montadas.js, client/public/ferramentas/meu-chat/js/lib/jszip.min.js, client/public/ferramentas/meu-chat/js/lib/playground-replit.js ⭐, client/public/ferramentas/meu-chat/js/lib/voz-conversa.js, client/public/ferramentas/mini-juridico/ferramentas/calculadora-sentenca.html, client/public/ferramentas/mini-juridico/ferramentas/colador.html, client/public/ferramentas/mini-juridico/ferramentas/comunicacoes.html, client/public/ferramentas/mini-juridico/ferramentas/conversor-indices.html, client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/index.html, client/public/ferramentas/mini-juridico/ferramentas/extrator-regras.html ⭐, client/public/ferramentas/mini-juridico/ferramentas/gerenciador-chaves.html ⭐, client/public/ferramentas/mini-juridico/ferramentas/leitor-md.html ⭐, client/public/ferramentas/mini-juridico/ferramentas/lib/jszip.min.js, client/public/ferramentas/mini-juridico/ferramentas/limpador.html, client/public/ferramentas/mini-juridico/ferramentas/mapa-rotas.html ⭐, client/public/ferramentas/mini-juridico/ferramentas/montador-padroes.html, client/public/ferramentas/mini-juridico/ferramentas/montador.html, client/public/ferramentas/mini-juridico/ferramentas/perito.html, client/public/ferramentas/mini-juridico/ferramentas/token-pdpj.html, client/public/ferramentas/mini-juridico/ferramentas/transcrever.html, client/public/ferramentas/mini-juridico/ferramentas/um-por-um.html, client/public/ferramentas/mini-juridico/js/00-core.js, client/public/ferramentas/mini-juridico/js/12-voz.js ⭐, client/public/ferramentas/mini-juridico/js/35-docx.js, client/public/ferramentas/mini-juridico/js/45-clientes.js, client/public/ferramentas/mini-juridico/js/60-codigos.js, client/public/ferramentas/mini-juridico/js/70-ferramentas.js ⭐, client/public/ferramentas/mini-juridico/js/72-terminal-pc.js, client/public/ferramentas/mini-juridico/js/80-config.js ⭐, client/public/ferramentas/mini-juridico/js/lib/ferr/montador_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/transcrever_html.js, client/public/ferramentas/mini-juridico/js/lib/playground-replit.js, client/public/ferramentas/mini-juridico/js/lib/sk-backup.js ⭐, client/public/ferramentas/mini-juridico/lib/jszip.min.js, client/public/ferramentas/mini-sk/js/00-core.js, client/public/ferramentas/mini-sk/js/50-tree.js, client/public/ferramentas/mini-sk/js/80-ai.js, client/public/ferramentas/mini-sk/js/87-links.js, client/public/ferramentas/mini-sk/js/88-inventario.js, client/public/ferramentas/mini-sk/js/89-config.js, client/public/ferramentas/mini-sk/js/92-playground.js, client/public/ferramentas/mini-sk/js/92c-importar.js, client/public/ferramentas/mini-sk/js/95-pwa.js, client/public/ferramentas/mini-sk/js/96-apk.js, client/public/ferramentas/mini-sk/js/97-analise.js, client/public/ferramentas/mini-sk/js/97d-faxina.js, client/public/ferramentas/mini-sk/js/98c-montar.js, client/public/ferramentas/mini-sk/js/98i-oficina.js, client/public/ferramentas/mini-sk/js/98k-versao-pronta.js, client/public/ferramentas/mini-sk/js/99-app.js, client/public/ferramentas/mini-sk/js/lib/ferr-embutidas.js ⭐, client/public/ferramentas/mini-sk/js/lib/jszip.min.js, client/public/ferramentas/mini-sk/js/lib/lab/30-analise.js, client/public/ferramentas/mini-sk/js/lib/sk-backup.js, client/public/ferramentas/mini-sk/js/lib/suas/corretor.js, client/public/ferramentas/mini-sk/js/lib/suas/faxina.js, client/public/ferramentas/mini-sk/js/lib/suas/laboratorio.js, client/public/ferramentas/mini-sk/js/lib/voz-conversa.js ⭐, client/public/ferramentas/mini-sk/lib/jszip.min.js, client/public/ferramentas/montador-receita.html, client/public/ferramentas/montador-sk.html ⭐, client/public/ferramentas/montador-universal.html, client/public/ferramentas/organizador.html, client/public/ferramentas/sk-mapa.html, client/public/ferramentas/testador-apis.html, client/public/ferramentas/um-por-um/js/10-projeto.js ⭐, client/public/ferramentas/um-por-um/js/40-ia.js, client/public/ferramentas/um-por-um/js/45-rascunho.js, client/public/ferramentas/um-por-um/js/46-molde.js, client/public/ferramentas/um-por-um/js/47-nuvem.js, client/public/ferramentas/um-por-um/js/48-anexar.js, client/public/ferramentas/um-por-um/js/58-receitas.js, client/public/ferramentas/um-por-um/js/59-salvar.js, client/public/ferramentas/um-por-um/js/lib/jszip.min.js, client/public/ferramentas/um-por-um/js/lib/playground-replit.js, client/public/ferramentas/verificador-citacoes.html, client/public/ferramentas/virar-app.html ⭐, client/public/sk-backup.js, client/src/lib/ouvir.ts, client/src/pages/codigo.tsx, client/src/pages/ferramentas.tsx, client/src/pages/filtrador.tsx, client/src/pages/jurisprudencia.tsx, client/src/pages/legal-assistant.tsx ⭐, client/src/pages/playground.tsx, client/src/pages/previdenciario.tsx
- **🐙 GitHub**: client/public/ferramentas/ai-studio/js/github-projeto.js ⭐, client/public/ferramentas/ai-studio/js/modo-juridico.js ⭐, client/public/ferramentas/ai-studio/js/receitas-guardar.js ⭐, client/public/ferramentas/ai-studio/js/sk-repo.js ⭐, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/github-projeto.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/modo-juridico.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/receitas-guardar.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/sk-repo.js, client/public/ferramentas/cacabug/ferramentas/faxina-sk.js ⭐, client/public/ferramentas/cacabug/ferramentas/sk-mapa.js ⭐, client/public/ferramentas/cacabug/ferramentas/um-por-um.js, client/public/ferramentas/cacabug/ferramentas/um-por-um/index.html ⭐, client/public/ferramentas/cacabug/ferramentas/virar-app.js, client/public/ferramentas/cacabug/js/47-abrir-github.js, client/public/ferramentas/cacabug/js/lib/chat-oficial.js, client/public/ferramentas/cacabug/js/lib/sk-repo.js, client/public/ferramentas/laboratorio-sk/ferramentas/chat-leve.html, client/public/ferramentas/laboratorio-sk/ferramentas/faxina-sk.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/sk-repo.js, client/public/ferramentas/meu-chat/js/37-arquivos.js, client/public/ferramentas/meu-chat/js/88-repo-terminal.js, client/public/ferramentas/mini-juridico/ferramentas/um-por-um.html, client/public/ferramentas/mini-juridico/js/52-github.js, client/public/ferramentas/mini-juridico/js/lib/receitas-guardar.js, client/public/ferramentas/mini-juridico/js/lib/sk-backup.js ⭐, client/public/ferramentas/mini-sk/js/87f-cofre-gh.js, client/public/ferramentas/mini-sk/js/90-github.js ⭐, client/public/ferramentas/mini-sk/js/91-acoes.js, client/public/ferramentas/mini-sk/js/96-apk.js, client/public/ferramentas/mini-sk/js/lib/ferr-embutidas.js ⭐, client/public/ferramentas/mini-sk/js/lib/receitas-guardar.js, client/public/ferramentas/mini-sk/js/lib/sk-backup.js, client/public/ferramentas/mini-sk/js/lib/suas/faxina.js, client/public/ferramentas/sk-mapa.html, client/public/ferramentas/um-por-um/js/10-projeto.js ⭐, client/public/ferramentas/um-por-um/js/47-nuvem.js, client/public/ferramentas/virar-app.html ⭐, client/public/sk-backup.js
- **📝 Word**: client/public/ferramentas/ai-studio/js/juridico-motor.js ⭐, client/public/ferramentas/ai-studio/js/kits-terminal.js ⭐, client/public/ferramentas/ai-studio/js/modo-juridico.js ⭐, client/public/ferramentas/ai-studio/js/pc-acoes.js ⭐, client/public/ferramentas/ai-studio/js/receitas-prontas.js ⭐, client/public/ferramentas/ai-studio/js/receitas.js ⭐, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/juridico-motor.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/kits-terminal.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/modo-juridico.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/pc-acoes.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/receitas-prontas.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/receitas.js, client/public/ferramentas/cacabug/ferramentas/catalogador.js, client/public/ferramentas/cacabug/ferramentas/cirurgiao.js, client/public/ferramentas/cacabug/ferramentas/extrator-regras.js, client/public/ferramentas/cacabug/ferramentas/faxina-sk.js ⭐, client/public/ferramentas/cacabug/ferramentas/laboratorio-html.js ⭐, client/public/ferramentas/cacabug/ferramentas/montador-universal.js, client/public/ferramentas/cacabug/ferramentas/projeto-lab.js, client/public/ferramentas/cacabug/ferramentas/raiox-projetos.js, client/public/ferramentas/cacabug/ferramentas/raiox.js, client/public/ferramentas/cacabug/ferramentas/restaurador.js, client/public/ferramentas/cacabug/ferramentas/testar-ia.js, client/public/ferramentas/cacabug/js/60-comparar.js, client/public/ferramentas/cacabug/js/70-ia.js ⭐, client/public/ferramentas/cacabug/js/99-app.js ⭐, client/public/ferramentas/cacabug/js/lib/kits-embutidos.js, client/public/ferramentas/juntador.html, client/public/ferramentas/kit-receitas.html, client/public/ferramentas/laboratorio-sk/ferramentas/desmontador-backup.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/faxina-sk.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-html.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/faxina.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/juntador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/18-lab-desmontar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/montador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/projeto-lab.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/94-lab-desmontar.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98x-raiox.js, client/public/ferramentas/laboratorio-sk/ferramentas/montador-universal.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/testar-ia.html ⭐, client/public/ferramentas/meu-chat/js/lib/ferramentas-montadas.js, client/public/ferramentas/meu-chat/js/lib/kits-terminal.js, client/public/ferramentas/mini-juridico/ferramentas/extrator-regras.html ⭐, client/public/ferramentas/mini-juridico/ferramentas/montador.html, client/public/ferramentas/mini-juridico/ferramentas/perito.html, client/public/ferramentas/mini-juridico/index.html, client/public/ferramentas/mini-juridico/js/15-importar.js, client/public/ferramentas/mini-juridico/js/20-processar.js, client/public/ferramentas/mini-juridico/js/30-editor.js, client/public/ferramentas/mini-juridico/js/35-docx.js, client/public/ferramentas/mini-juridico/js/40-conversa.js ⭐, client/public/ferramentas/mini-juridico/js/45-clientes.js, client/public/ferramentas/mini-juridico/js/50-documentos.js, client/public/ferramentas/mini-juridico/js/55-biblioteca.js, client/public/ferramentas/mini-juridico/js/70-ferramentas.js ⭐, client/public/ferramentas/mini-juridico/js/72-terminal-pc.js, client/public/ferramentas/mini-juridico/js/80-config.js ⭐, client/public/ferramentas/mini-juridico/js/lib/ferr/extrator-regras_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/montador_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/perito_html.js, client/public/ferramentas/mini-juridico/js/lib/receitas-prontas.js, client/public/ferramentas/mini-juridico/sw.js, client/public/ferramentas/mini-sk/js/10-fs.js, client/public/ferramentas/mini-sk/js/20-zip.js ⭐, client/public/ferramentas/mini-sk/js/86d-kits.js, client/public/ferramentas/mini-sk/js/87b-esquema.js, client/public/ferramentas/mini-sk/js/88-inventario.js, client/public/ferramentas/mini-sk/js/96-apk.js, client/public/ferramentas/mini-sk/js/97-analise.js, client/public/ferramentas/mini-sk/js/98i-oficina.js, client/public/ferramentas/mini-sk/js/lib/ferr-embutidas.js ⭐, client/public/ferramentas/mini-sk/js/lib/oficina-motor.js, client/public/ferramentas/mini-sk/js/lib/receitas-prontas.js, client/public/ferramentas/mini-sk/js/lib/suas/faxina.js, client/public/ferramentas/mini-sk/js/lib/suas/laboratorio.js, client/public/ferramentas/montador-receita.html, client/public/ferramentas/montador-universal.html, client/public/ferramentas/verificador-citacoes.html, client/public/plano-b.js, client/public/sk-porteiro.js, client/service-worker.js, client/src/pages/admin.tsx, client/src/pages/ferramentas.tsx, client/src/pages/filtrador.tsx, client/src/pages/jurisprudencia.tsx, client/src/pages/legal-assistant.tsx ⭐, server/routes/drive-sync.ts, server/routes/extra.ts, server/routes/settings.ts, server/routes/upload.ts, service-worker.js ⭐
- **🧮 Cálculo judicial**: client/public/ferramentas/ai-studio/js/receitas-prontas.js ⭐, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/receitas-prontas.js, client/public/ferramentas/cacabug/ferramentas/banco-neon.js, client/public/ferramentas/calculadora-sentenca.html, client/public/ferramentas/laboratorio-sk/ferramentas/banco-neon.html, client/public/ferramentas/meu-chat/js/lib/ferramentas-montadas.js, client/public/ferramentas/meu-chat/js/lib/guia-maikon.js, client/public/ferramentas/meu-chat/js/lib/guia-versoes.js, client/public/ferramentas/mini-juridico/ferramentas/banco-neon.html, client/public/ferramentas/mini-juridico/ferramentas/calculadora-sentenca.html, client/public/ferramentas/mini-juridico/ferramentas/conversor-indices.html, client/public/ferramentas/mini-juridico/ferramentas/montador-padroes.html, client/public/ferramentas/mini-juridico/js/45-clientes.js, client/public/ferramentas/mini-juridico/js/55-biblioteca.js, client/public/ferramentas/mini-juridico/js/70-ferramentas.js ⭐, client/public/ferramentas/mini-juridico/js/80-config.js ⭐, client/public/ferramentas/mini-juridico/js/lib/ferr/banco-neon_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/calculadora-sentenca_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/conversor-indices_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/montador-padroes_html.js, client/public/ferramentas/mini-juridico/js/lib/receitas-prontas.js, client/public/ferramentas/mini-sk/js/88-inventario.js, client/public/ferramentas/mini-sk/js/lib/ferr-embutidas.js ⭐, client/public/ferramentas/mini-sk/js/lib/guia-maikon.js ⭐, client/public/ferramentas/mini-sk/js/lib/receitas-prontas.js, client/src/pages/ferramentas.tsx, client/src/pages/playground.tsx, client/src/pages/templates-juridicos.tsx
- **📷 Câmera**: client/public/ferramentas/ai-studio/js/voz-conversa.js, client/public/ferramentas/cacabug/ferramentas/ai-studio/js/voz-conversa.js, client/public/ferramentas/cacabug/ferramentas/catalogador.js, client/public/ferramentas/cacabug/ferramentas/sk-mapa.js ⭐, client/public/ferramentas/cacabug/ferramentas/um-por-um.js, client/public/ferramentas/cacabug/ferramentas/um-por-um/index.html ⭐, client/public/ferramentas/cacabug/js/60-comparar.js, client/public/ferramentas/cacabug/js/lib/chat-oficial.js, client/public/ferramentas/cacabug/js/lib/expo-core.js, client/public/ferramentas/laboratorio-sk/ferramentas/chat-leve.html, client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/40-voz.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/47-voz-clonada.js ⭐, client/public/ferramentas/meu-chat/js/39-qr.js, client/public/ferramentas/meu-chat/js/lib/voz-conversa.js, client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/40-voz.js, client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/47-voz-clonada.js, client/public/ferramentas/mini-juridico/js/12-voz.js ⭐, client/public/ferramentas/mini-juridico/js/lib/ferr/estudio-historias.js, client/public/ferramentas/mini-sk/js/88-inventario.js, client/public/ferramentas/mini-sk/js/96c-preparar.js, client/public/ferramentas/mini-sk/js/98f-simular.js, client/public/ferramentas/mini-sk/js/lib/expo-core.js ⭐, client/public/ferramentas/mini-sk/js/lib/ferr-embutidas.js ⭐, client/public/ferramentas/mini-sk/js/lib/voz-conversa.js ⭐, client/public/ferramentas/sk-mapa.html, client/public/ferramentas/um-por-um/js/40-ia.js, client/src/lib/ouvir.ts
- **📄 PDF**: client/public/ferramentas/cacabug/ferramentas/catalogador.js, client/public/ferramentas/cacabug/ferramentas/cirurgiao.js, client/public/ferramentas/cacabug/ferramentas/iara-mapeador.js, client/public/ferramentas/cacabug/ferramentas/meu-caminho.js, client/public/ferramentas/cacabug/ferramentas/montador-universal.js, client/public/ferramentas/cacabug/ferramentas/raiox.js, client/public/ferramentas/cacabug/ferramentas/testar-ia.js, client/public/ferramentas/cacabug/ferramentas/triagem.js, client/public/ferramentas/cacabug/js/60-comparar.js, client/public/ferramentas/calculadora-sentenca.html, client/public/ferramentas/laboratorio-sk/ferramentas/iara-mapeador.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/18-lab-desmontar.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/montador.html, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/94-lab-desmontar.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98x-raiox.js, client/public/ferramentas/laboratorio-sk/ferramentas/meu-caminho.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/montador-universal.html ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/testar-ia.html ⭐, client/public/ferramentas/mini-juridico/ferramentas/calculadora-sentenca.html, client/public/ferramentas/mini-juridico/ferramentas/limpador.html, client/public/ferramentas/mini-juridico/ferramentas/montador-padroes.html, client/public/ferramentas/mini-juridico/ferramentas/montador.html, client/public/ferramentas/mini-juridico/ferramentas/perito.html, client/public/ferramentas/mini-juridico/js/15-importar.js, client/public/ferramentas/mini-juridico/js/30-editor.js, client/public/ferramentas/mini-juridico/js/lib/ferr/calculadora-sentenca_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/limpador_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/montador_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/montador-padroes_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/perito_html.js, client/public/ferramentas/mini-sk/js/87b-esquema.js, client/public/ferramentas/mini-sk/js/88-inventario.js, client/public/ferramentas/mini-sk/js/97-analise.js, client/public/ferramentas/mini-sk/js/lib/ferr-embutidas.js ⭐, client/public/ferramentas/mini-sk/js/lib/suas/comparador.js, client/public/ferramentas/montador-universal.html, client/public/ferramentas/organizador.html, client/public/ferramentas/verificador-citacoes.html, client/public/sk-porteiro.js, client/src/pages/playground.tsx, client/src/pages/previdenciario.tsx, server/routes/upload.ts
- **🗺 Gráficos**: client/public/ferramentas/cacabug/ferramentas/catalogador.js, client/public/ferramentas/cacabug/ferramentas/cirurgiao.js, client/public/ferramentas/cacabug/ferramentas/triagem.js, client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/03-dependencias.js, client/public/ferramentas/mini-sk/js/86-terminal.js, client/public/ferramentas/mini-sk/js/88-inventario.js, client/public/ferramentas/mini-sk/js/97-analise.js, client/src/components/ui/chart.tsx
- **🏦 Banco Central**: client/public/ferramentas/calculadora-sentenca.html, client/public/ferramentas/mini-juridico/ferramentas/calculadora-sentenca.html, client/public/ferramentas/mini-juridico/js/lib/ferr/calculadora-sentenca_html.js
- **🌐 Pesquisa na internet**: client/public/ferramentas/laboratorio-sk/ferramentas/navegador-sk/js/10-busca.js ⭐, client/public/ferramentas/laboratorio-sk/ferramentas/navegador-sk/js/40-pagina.js ⭐, client/public/ferramentas/meu-chat/js/50-internet.js, client/public/ferramentas/meu-chat/js/lib/ferramentas-montadas.js, client/public/ferramentas/mini-juridico/ferramentas/extrator.html, client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/10-busca.js, client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/40-pagina.js, client/public/ferramentas/mini-juridico/js/16-internet.js, client/public/ferramentas/mini-juridico/js/lib/ferr/extrator_html.js, client/public/ferramentas/mini-juridico/js/lib/ferr/navegador-sk.js, client/public/ferramentas/mini-sk/js/80-ai.js, client/public/ferramentas/mini-sk/js/80b-web.js, client/public/ferramentas/mini-sk/js/86h-navegador.js, client/public/ferramentas/mini-sk/js/88-inventario.js, client/public/ferramentas/mini-sk/js/96-apk.js, client/public/ferramentas/mini-sk/js/96d-exe-minisk.js, client/public/ferramentas/verificador-citacoes.html

## Cada código

### 58b playground playground igual ao do mini jurídico replit

**client/public/ferramentas/um-por-um/js/58b-playground.js** — 2.1 KB, 22 linhas, 5 funções
- O que faz: "58b-playground (26/12) · 🧪 PLAYGROUND igual ao do mini jurídico / Replit"
- Usa: 💾 Salva no aparelho
- Algumas funções: ler, gravar, igual, terminal, abrir
- 🚨 Tem marca da Replit (pode parar fora de lá).

### aberto pelo index arquivo apk pwa sem servidor endereços com ex

**client/src/App.tsx** — 8.1 KB, 181 linhas, 3 funções
- O que faz: "28/10: aberto pelo index (arquivo, APK, PWA sem servidor) → endereços com # (ex."
- Algumas funções: PageLoader, Router, App

### abrir github

**client/public/ferramentas/cacabug/js/47-abrir-github.js** — 18.9 KB, 220 linhas, 20 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP, 🐙 GitHub, 📲 Instalável (PWA)
- Fala com: api.github.com, github.com
- Algumas funções: tipo, raizDe, escolherIndex, peso, swPronto, abrirApp, ler, mostrar, b64, gh, slug, formGithub, fim, guardarGithub, passo
- 🚨 Tem marca da Replit (pode parar fora de lá).

### accordion

**client/src/components/ui/accordion.tsx** — 2.0 KB, 56 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### acoes

**client/public/ferramentas/mini-sk/js/91-acoes.js** — 14.4 KB, 232 linhas, 18 funções
- O que faz: "========================================================================="
- Usa: 🐙 GitHub
- Fala com: api.github.com, github.com
- Algumas funções: fs, gh, ic, stop, status, base, mount, pickRepo, load, renderWorkflows, renderRuns, onClick, follow, tick, detail

### acorn min (3 versões)

**client/public/ferramentas/cacabug/lib/acorn.min.js** ⭐ mais completa — 125.2 KB, 11 linhas, 64 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: _e, L, O, A, v, G, ze, M, B, Ae, Ot, Bt, Ne, Ut, ce

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/lib/acorn.min.js** — 125.2 KB, 11 linhas, 64 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: _e, L, O, A, v, G, ze, M, B, Ae, Ot, Bt, Ne, Ut, ce

**client/public/ferramentas/mini-sk/js/lib/acorn.min.js** — 125.2 KB, 10 linhas, 64 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: _e, L, O, A, v, G, ze, M, B, Ae, Ot, Bt, Ne, Ut, ce

### admin

**client/src/pages/admin.tsx** — 18.1 KB, 384 linhas, 6 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🔊 Fala (TTS), 📝 Word, ⚖️ DJEN/CNJ/tribunal
- Bibliotecas: docx
- Algumas funções: AdminPage, loadAll, loadEnv, handleSetEnv, handleRunQuery, formatUptime

### ai

**client/public/ferramentas/mini-sk/js/80-ai.js** — 97.5 KB, 1109 linhas, 86 funções
- O que faz: "========================================================================="
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 🌐 Pesquisa na internet, 💾 Salva no aparelho, 📂 Abre arquivos
- Fala com: api.groq.com, console.groq.com, generativelanguage.googleapis.com, aistudio.google.com, openrouter.ai, api.anthropic.com, console.anthropic.com, api.x.ai, console.x.ai, api.perplexity.ai, www.perplexity.ai, api.openai.com, platform.openai.com, openapi.monica.im, platform.monica.im, ollama.com, api.exemplo.com
- Algumas funções: fs, detect, saveKeys, current, curInfo, tok, adjust, aiFetch, errorText, gFetch, geminiBody, listModels, paraAnthropic, paraOpenAI, temImagem
- 🚨 Tem marca da Replit (pode parar fora de lá).

### ai studio baixar seguro js a todo baixar do app passa por aqui (2 versões)

**client/public/ferramentas/ai-studio/js/baixar-seguro.js** ⭐ mais completa — 2.5 KB, 29 linhas, 1 funções
- O que faz: "AI Studio — baixar-seguro.js (11/12-A): todo "baixar" do app passa por aqui."
- Algumas funções: fim

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/baixar-seguro.js** — 2.5 KB, 29 linhas, 1 funções
- O que faz: "AI Studio — baixar-seguro.js (11/12-A): todo "baixar" do app passa por aqui."
- Algumas funções: fim

### ai studio ferramentas extras js g as ferramentas soltas agora vêm den (2 versões)

**client/public/ferramentas/ai-studio/js/ferramentas-extras.js** ⭐ mais completa — 140.5 KB, 30 linhas, 107 funções
- O que faz: "AI Studio — ferramentas-extras.js (10/12-G): as ferramentas soltas agora vêm DEN" — botões: ' + t.nome + '
- Usa: 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip, Tailwind
- Fala com: cdnjs.cloudflare.com, cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com
- Algumas funções: $, aviso, MONT, salvarMont, carregarZip, fechaChave, pedacos, add, pintarProj, verArquivo, etiqueta, sugerido, levar, pintarMont, editar
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/ferramentas-extras.js** — 140.5 KB, 30 linhas, 107 funções
- O que faz: "AI Studio — ferramentas-extras.js (10/12-G): as ferramentas soltas agora vêm DEN" — botões: ' + t.nome + '
- Usa: 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip, Tailwind
- Fala com: cdnjs.cloudflare.com, cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com
- Algumas funções: $, aviso, MONT, salvarMont, carregarZip, fechaChave, pedacos, add, pintarProj, verArquivo, etiqueta, sugerido, levar, pintarMont, editar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### ai studio github projeto js projeto do github igual ao do meu (2 versões)

**client/public/ferramentas/ai-studio/js/github-projeto.js** ⭐ mais completa — 16.3 KB, 132 linhas, 21 funções
- O que faz: "AI Studio — github-projeto.js (10/12): 🐙 PROJETO DO GITHUB, igual ao ☁️ do Meu"
- Usa: 🗜 ZIP, 🐙 GitHub, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Fala com: api.github.com
- Algumas funções: T, esc, token, gh, janela, pedirToken, abrir, pintar, arvoreDe, blob, baixarArq, tam, menuRepo, pintar, trazer

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/github-projeto.js** — 16.3 KB, 132 linhas, 21 funções
- O que faz: "AI Studio — github-projeto.js (10/12): 🐙 PROJETO DO GITHUB, igual ao ☁️ do Meu"
- Usa: 🗜 ZIP, 🐙 GitHub, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Fala com: api.github.com
- Algumas funções: T, esc, token, gh, janela, pedirToken, abrir, pintar, arvoreDe, blob, baixarArq, tam, menuRepo, pintar, trazer

### ai studio isolado js a a ia isolada igual ao index sozinho (2 versões)

**client/public/ferramentas/ai-studio/js/isolado.js** ⭐ mais completa — 2.6 KB, 43 linhas, 3 funções
- O que faz: "AI Studio — isolado.js (27/12-A) · A IA ISOLADA, igual ao index sozinho."
- Algumas funções: forcarLimpo, encurtar, ligar

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/isolado.js** — 2.6 KB, 43 linhas, 3 funções
- O que faz: "AI Studio — isolado.js (27/12-A) · A IA ISOLADA, igual ao index sozinho."
- Algumas funções: forcarLimpo, encurtar, ligar

### ai studio montar app js x montar app o jeito fácil de usar a rec (2 versões)

**client/public/ferramentas/ai-studio/js/montar-app.js** ⭐ mais completa — 5.6 KB, 57 linhas, 6 funções
- O que faz: "AI Studio — montar-app.js (21/12-X) · 🧱 MONTAR APP: o jeito fácil de usar a rec"
- Usa: 📂 Abre arquivos
- Algumas funções: $id, esc, aviso, painel, lista, botao

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/montar-app.js** — 5.6 KB, 57 linhas, 6 funções
- O que faz: "AI Studio — montar-app.js (21/12-X) · 🧱 MONTAR APP: o jeito fácil de usar a rec"
- Usa: 📂 Abre arquivos
- Algumas funções: $id, esc, aviso, painel, lista, botao

### ai studio pacotes js (2 versões)

**client/public/ferramentas/ai-studio/js/pacotes.js** ⭐ mais completa — 10.8 KB, 106 linhas, 16 funções
- O que faz: "AI Studio — pacotes.js (05/12)"
- Usa: 💾 Salva no aparelho
- Algumas funções: ler, gravar, noPC, tok, toast, textoLigado, painel, pintar, chip, chipSaldo, pausa, garantirTerminal, rodar, salvar, botoes

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/pacotes.js** — 10.8 KB, 106 linhas, 16 funções
- O que faz: "AI Studio — pacotes.js (05/12)"
- Usa: 💾 Salva no aparelho
- Algumas funções: ler, gravar, noPC, tok, toast, textoLigado, painel, pintar, chip, chipSaldo, pausa, garantirTerminal, rodar, salvar, botoes

### ai studio pc (2 versões)

**client/public/ferramentas/ai-studio/index.html** ⭐ mais completa — 125.2 KB, 1959 linhas, 185 funções
- O que faz: "AI Studio PC" — telas/seções: 🤖 AI Studio PC v27/12-A · 💻 Editor · 🧠 Cérebro ( 0 ) · ⚙️ Configurações · ＋ Novo Chat — botões: ☰ · 🔄 · ＋ · 💻 · 🧠 · 🧩 · ⌨️ · ⏱ · ⚙️ · ⋯
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip, React
- Fala com: api.openai.com, api.groq.com, openrouter.ai, api.deepseek.com, api.mistral.ai, api.x.ai, api.perplexity.ai, openapi.monica.im, generativelanguage.googleapis.com, api.anthropic.com, corsproxy.io, google.serper.dev, unpkg.com
- Algumas funções: desligar, rol, desligar, rol, $, est, uid, isMobile, escapeHtml, copyText, S, activeConv, MODULE_Storage, pacote, idb
- 🚨 Tem marca da Replit (pode parar fora de lá).
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/cacabug/ferramentas/ai-studio/index.html** — 125.2 KB, 1959 linhas, 185 funções
- O que faz: "AI Studio PC" — telas/seções: 🤖 AI Studio PC v27/12-A · 💻 Editor · 🧠 Cérebro ( 0 ) · ⚙️ Configurações · ＋ Novo Chat — botões: ☰ · 🔄 · ＋ · 💻 · 🧠 · 🧩 · ⌨️ · ⏱ · ⚙️ · ⋯
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip, React
- Fala com: api.openai.com, api.groq.com, openrouter.ai, api.deepseek.com, api.mistral.ai, api.x.ai, api.perplexity.ai, openapi.monica.im, generativelanguage.googleapis.com, api.anthropic.com, corsproxy.io, google.serper.dev, unpkg.com
- Algumas funções: desligar, rol, desligar, rol, $, est, uid, isMobile, escapeHtml, copyText, S, activeConv, MODULE_Storage, pacote, idb
- 🚨 Tem marca da Replit (pode parar fora de lá).
- 📎 Depende de arquivos .js separados (precisa deles junto).

### ai studio pc acoes js (2 versões)

**client/public/ferramentas/ai-studio/js/pc-acoes.js** ⭐ mais completa — 10.6 KB, 116 linhas, 13 funções
- O que faz: "AI Studio — pc-acoes.js (01/12)"
- Usa: 🔊 Fala (TTS), 📝 Word
- Algumas funções: $id, toast, pausa, PC, ligado, mandar, escrever, b64, kit, escreverArquivo, precisaLigado, barra, bt

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/pc-acoes.js** — 10.6 KB, 116 linhas, 13 funções
- O que faz: "AI Studio — pc-acoes.js (01/12)"
- Usa: 🔊 Fala (TTS), 📝 Word
- Algumas funções: $id, toast, pausa, PC, ligado, mandar, escrever, b64, kit, escreverArquivo, precisaLigado, barra, bt

### ai studio repo ais js o repositório do github como banco sk repo (2 versões)

**client/public/ferramentas/ai-studio/js/repo-ais.js** ⭐ mais completa — 1.7 KB, 26 linhas, 1 funções
- O que faz: "AI Studio — repo-ais.js (05/12): ☁️ o repositório do GitHub como banco (SK_REPO)"
- Algumas funções: dia

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/repo-ais.js** — 1.7 KB, 26 linhas, 1 funções
- O que faz: "AI Studio — repo-ais.js (05/12): ☁️ o repositório do GitHub como banco (SK_REPO)"
- Algumas funções: dia

### ai studio tela compacta js j (2 versões)

**client/public/ferramentas/ai-studio/js/tela-compacta.js** ⭐ mais completa — 1.7 KB, 26 linhas, 3 funções
- O que faz: "AI Studio — tela-compacta.js (06/12-J)"
- Usa: 💾 Salva no aparelho
- Algumas funções: aberto, aplicar, botao

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/tela-compacta.js** — 1.7 KB, 26 linhas, 3 funções
- O que faz: "AI Studio — tela-compacta.js (06/12-J)"
- Usa: 💾 Salva no aparelho
- Algumas funções: aberto, aplicar, botao

### ai studio terminal claro js x (2 versões)

**client/public/ferramentas/ai-studio/js/terminal-claro.js** ⭐ mais completa — 1.6 KB, 23 linhas, 1 funções
- O que faz: "AI Studio — terminal-claro.js (21/12-X)"
- Usa: 💾 Salva no aparelho
- Algumas funções: botao

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/terminal-claro.js** — 1.6 KB, 23 linhas, 1 funções
- O que faz: "AI Studio — terminal-claro.js (21/12-X)"
- Usa: 💾 Salva no aparelho
- Algumas funções: botao

### ai studio voz ais js liga o conversar por voz sk voz neste chat (2 versões)

**client/public/ferramentas/ai-studio/js/voz-ais.js** ⭐ mais completa — 981 B, 21 linhas, 0 funções
- O que faz: "AI Studio — voz-ais.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) neste chat."

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/voz-ais.js** — 981 B, 21 linhas, 0 funções
- O que faz: "AI Studio — voz-ais.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) neste chat."

### ais tudo (2 versões)

**client/public/ferramentas/ai-studio/js/ais-tudo.js** ⭐ mais completa — 11.7 KB, 119 linhas, 21 funções
- O que faz: "========================================================================="
- Usa: 🔊 Fala (TTS), 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Algumas funções: $id, toast, pausa, PCX, NO_PC, K, lerTema, aplicarTema, botaoTema, escolher, projeto, b64, ponte, mandar, garantir

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/ais-tudo.js** — 11.7 KB, 119 linhas, 21 funções
- O que faz: "========================================================================="
- Usa: 🔊 Fala (TTS), 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Algumas funções: $id, toast, pausa, PCX, NO_PC, K, lerTema, aplicarTema, botaoTema, escolher, projeto, b64, ponte, mandar, garantir

### alert

**client/src/components/ui/alert.tsx** — 1.6 KB, 60 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### alert dialog

**client/src/components/ui/alert-dialog.tsx** — 4.3 KB, 140 linhas, 2 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: AlertDialogHeader, AlertDialogFooter

### analisador automático debugger visual (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/debug-visual.html** ⭐ mais completa — 37.5 KB, 1166 linhas, 17 funções
- O que faz: "Analisador Automático + Debugger Visual" — telas/seções: 🔍 Analisador Automático + Debugger Visual · 📊 Resumo da Análise · 🎯 Problemas Críticos Encontrados · 📦 Dependências Detectadas · ⚠️ Todos os Problemas Encontrados — botões: Selecionar ZIP · 📊 Visão Geral · ⚠️ Problemas · 🔌 Endpoints · 🔗 Vínculos Replit · 🔍 Debugger Visual · 📋 Relatório · 📝 Markdown · 📊 JSON · 🌐 HTML
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Algumas funções: desligar, rol, handleFile, analyzeProject, analyzeConfig, analyzeDependencies, analyzeEndpoints, analyzeReplitBindings, analyzeErrors, analyzeDataFlow, analyzeSecurity, displayResults, switchTab, calculateHealth, exportReport
- 🚨 Tem marca da Replit (pode parar fora de lá).
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/cacabug/ferramentas/debug-visual.js** — 37.7 KB, 3 linhas, 15 funções
- O que faz: "Analisador Automático + Debugger Visual" — telas/seções: 🔍 Analisador Automático + Debugger Visual · 📊 Resumo da Análise · 🎯 Problemas Críticos Encontrados · 📦 Dependências Detectadas · ⚠️ Todos os Problemas Encontrados — botões: Selecionar ZIP · 📊 Visão Geral · ⚠️ Problemas · 🔌 Endpoints · 🔗 Vínculos Replit · 🔍 Debugger Visual · 📋 Relatório · 📝 Markdown · 📊 JSON · 🌐 HTML
- Usa: 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Algumas funções: handleFile, analyzeProject, analyzeConfig, analyzeDependencies, analyzeEndpoints, analyzeReplitBindings, analyzeErrors, analyzeDataFlow, analyzeSecurity, displayResults, switchTab, calculateHealth, exportReport, downloadFile, escapeHtml
- 🚨 Tem marca da Replit (pode parar fora de lá).

### analisador corretor automático

**client/public/ferramentas/cacabug/ferramentas/analisador-corretor.js** — 38.2 KB, 3 linhas, 3 funções
- O que faz: "Analisador + Corretor Automático" — telas/seções: 🔧 Analisador + Corretor Automático (SEM SLICE!) · 📁 Carregar Projeto · 📊 Informações · 📊 Estatísticas · 🔎 Filtros — botões: 📁 Upload · 🔍 Análise · 💡 Soluções · 🤖 Auto-Fix · 🧠 IA · 💾 Exportar · 🔍 Analisar TUDO · 🗑️ Limpar · Todos · 🔴 Crítico
- Usa: 🤖 IA, 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Fala com: api.anthropic.com, generativelanguage.googleapis.com, api.openai.com, api.groq.com
- Algumas funções: exemplo, inputs, escolhe

### analisador de projeto

**client/public/ferramentas/cacabug/ferramentas/analisador-projeto.js** — 21.1 KB, 3 linhas, 22 funções
- O que faz: "Analisador de Projeto" — telas/seções: 🔍 Analisador de Projeto · Clique ou arraste o ZIP aqui · 📊 Resumo · 🌳 Estrutura de Arquivos · 📋 PLANO DO PROJETO — botões: 📋 Copiar · ⬇ .md · ⬇ .bat
- Usa: 🗜 ZIP, ☁️ Banco online
- Bibliotecas: JSZip, Tailwind
- Fala com: registry.npmjs.org
- Algumas funções: analyze, runAnalysis, detectRoot, buildStats, buildTree, extBadge, printTree, buildPlano, buildCommands, buildFilesContent, detectTechs, describeStructure, getKeyFiles, guessFunction, getDeps
- 🚨 Tem marca da Replit (pode parar fora de lá).

### analisador local de projetos

**client/public/ferramentas/meu-chat/js/lib/ferramentas-montadas.js** — 586.8 KB, 5 linhas, 400 funções
- O que faz: "Analisador Local de Projetos — V2" — telas/seções: Analisador Local de Projetos — V2 · ${escapeHtml(path)} · Índice do arquivo · Relatório de código · 🔍 Analisador — botões: 📁 Selecionar pasta · 📄 Selecionar arquivos · 📋 Colar código · ➕ Novo arquivo · 💾 Salvar agora · ⬇️ Baixar atual · Exportar Markdown · Exportar HTML · Pesquisar · Limpar tudo
- Usa: 🤖 IA, 🎤 Ditado, 📝 Word, 🗜 ZIP, 🔎 OCR, ⚖️ DJEN/CNJ/tribunal, 🧮 Cálculo judicial, 🌐 Pesquisa na internet, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip, Tesseract, Firebase
- Fala com: cdnjs.cloudflare.com, cdn.jsdelivr.net, stuartk.com, raw.github.com, github.com, stuk.github.io, aistudio.google.com, dev.to, discuss.ai.google.dev, openapi.monica.im, generativelanguage.googleapis.com, corsproxy.io, api.groq.com, api.openai.com, openrouter.ai, api.perplexity.ai, platform.monica.im, monica.im, api.allorigins.win, api.codetabs.com, r.jina.ai, html.duckduckgo.com, translate.googleapis.com, www.tjmg.jus.br, www.stj.jus.br
- Algumas funções: $, extension, normalize, setStatus, formatBytes, importFiles, renderFileList, openFile, updateEditorInfo, scheduleSave, saveProject, restoreProject, pasteCode, newFile, downloadCurrent
- 🔑 Tem chave ou senha ESCRITA no código — troque a chave e tire do arquivo antes de publicar.
- 🚨 Tem marca da Replit (pode parar fora de lá).

### analisador universal de projetos

**client/public/ferramentas/cacabug/ferramentas/analisador-universal.js** — 43.5 KB, 3 linhas, 45 funções
- O que faz: "🔧 Analisador Universal de Projetos" — telas/seções: Analisador Universal de Projetos · Analisador Universal · Diagnóstico · Gerar Arquivos · Exportar — botões: 📂 Importar ZIP · 📁 Importar Pasta · 💾 Exportar ZIP · ▼ Expandir · ▶ Recolher · 🔍 Filtrar · ⚡ Analisar · 💾 Salvar · 🧹 Limpar Replit · \n ⚙️ Ver arquivos para gerar → \n
- Usa: 🗜 ZIP, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Algumas funções: handleFileInput, importZip, handleFolderInput, tryDecodeText, renderTree, buildTree, renderNode, countFiles, toggleFolder, expandAll, collapseAll, filterFiles, getFileIcon, formatSize, openFile
- 🚨 Tem marca da Replit (pode parar fora de lá).

### analise

**client/public/ferramentas/mini-sk/js/97-analise.js** — 47.0 KB, 455 linhas, 32 funções
- O que faz: "========================================================================="
- Usa: 📄 PDF, 📝 Word, 🗜 ZIP, 🔎 OCR, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 🗺 Gráficos
- Bibliotecas: jsPDF, pdf.js, JSZip, Tesseract, mammoth, Tailwind, highlight.js, Monaco, CodeMirror, Supabase
- Fala com: www.npmjs.com
- Algumas funções: fs, explain, scriptHelp, parseCatalog, analyze, addUse, treeText, walk, planMD, unifiedPkg, sortObj, batText, cercaMD, langMD, blocoMD
- 🚨 Tem marca da Replit (pode parar fora de lá).

### anexar t tudo em js sem janelinha

**client/public/ferramentas/um-por-um/js/48-anexar.js** — 11.1 KB, 86 linhas, 14 funções
- O que faz: "48-anexar (26/12-T) · tudo em JS, sem janelinha"
- Usa: 💾 Salva no aparelho, 📂 Abre arquivos
- Fala com: github.com
- Algumas funções: $, extDe, carregarImg, paraJpeg, reduzir, juntar, pintarImgs, painel, b64bytes, repoCerto, porArq, abrirRepo, abrirOque, tam

### antes sem database url isto derrubava o servidor na hora de ligar

**shared/db.ts** — 742 B, 19 linhas, 0 funções
- O que faz: "🔧 28/10: antes, sem DATABASE_URL isto DERRUBAVA o servidor na hora de ligar"
- Usa: ☁️ Banco online

### api

**client/public/ferramentas/mini-sk/js/98-api.js** — 12.0 KB, 150 linhas, 16 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Algumas funções: fs, lineOf, analyze, toRe, fullPath, req, save, $, show, send, hint, allGet, build, $, scan

### apk

**client/public/ferramentas/mini-sk/js/96-apk.js** — 93.0 KB, 1573 linhas, 41 funções
- O que faz: "========================================================================="
- Usa: 🔊 Fala (TTS), 🎤 Ditado, 📝 Word, 🗜 ZIP, 🐙 GitHub, 🌐 Pesquisa na internet, 📂 Abre arquivos
- Fala com: schemas.android.com, appassets.androidplatform.net, duckduckgo.com, api.github.com
- Algumas funções: fs, wfNome, receitas, mandar, salvar, nomeDe, local, slug, pkgPart, readCfg, validPkg, prepare, servir, EXE_RECEITA, temServidor

### app (3 versões)

**client/public/ferramentas/cacabug/js/99-app.js** ⭐ mais completa — 22.1 KB, 221 linhas, 9 funções
- O que faz: "========================================================================="
- Usa: 📝 Word, 🗜 ZIP
- Fala com: expo.dev
- Algumas funções: $, irPara, telaProjetos, escolherArquivos, prepararEas, v, telaDiagnostico, textoDiag, iniciar
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/mini-juridico/js/99-app.js** — 2.1 KB, 31 linhas, 1 funções
- O que faz: "========================================================================="
- Usa: 📲 Instalável (PWA)
- Algumas funções: statusChave

**client/public/ferramentas/um-por-um/js/99-app.js** — 1.2 KB, 16 linhas, 1 funções
- O que faz: "99-app */"
- Usa: 💾 Salva no aparelho
- Algumas funções: pinta

### arquivo de chaves do maikon o mesmo formato no mini sk no meu chat e no qu (2 versões)

**client/public/ferramentas/meu-chat/js/lib/cofre-arquivo.js** ⭐ mais completa — 3.9 KB, 61 linhas, 8 funções
- O que faz: "🔐 Arquivo de chaves do Maikon — o MESMO formato no Mini SK, no Meu Chat e no qu"
- Algumas funções: b64, deB64, chaveDaSenha, normal, selar, abrir, contar, mascara

**client/public/ferramentas/mini-sk/js/lib/cofre-arquivo.js** — 3.9 KB, 61 linhas, 8 funções
- O que faz: "🔐 Arquivo de chaves do Maikon — o MESMO formato no Mini SK, no Meu Chat e no qu"
- Algumas funções: b64, deB64, chaveDaSenha, normal, selar, abrir, contar, mascara

### arrumador de backups

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/arrumador.html** — 126.7 KB, 407 linhas, 136 funções
- O que faz: "Arrumador de Backups" — telas/seções: 🗃 Arrumador de Backups · ⬇ Baixar (só o que está marcado) · 📁 ' + esc(proj) + ' ' + l.length + ' — botões: 📂 Importar (vários de uma vez) · ☑ Marcar todos · ☐ Desmarcar · 🧹 Começar de novo · 📦 Baixar zip organizado · 📂 Baixar este projeto para o Mini SK
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: desligar, rol, desligar, rol, s, u, o, h, A, n, s, n, f, s, n
- 🚨 Tem marca da Replit (pode parar fora de lá).

### as tabelas fixas do sk jurídico meu chat só cria o que falta não apaga na

**client/public/ferramentas/mini-sk/js/lib/tabelas-apps-sql.js** — 26.0 KB, 3 linhas, 0 funções
- O que faz: "as 33 tabelas fixas do SK Jurídico + Meu Chat (só cria o que falta, não apaga na"
- Usa: ☁️ Banco online
- 🚨 Tem marca da Replit (pode parar fora de lá).

### aspect ratio

**client/src/components/ui/aspect-ratio.tsx** — 140 B, 6 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### assinatura digital birdid vidaas a1 a3 iti

**server/routes/assinatura.ts** — 10.7 KB, 277 linhas, 3 funções
- O que faz: "* Assinatura Digital — BirdID + VIDaaS + A1/A3 (ITI)"
- Fala com: birdid.com.br, apiv2.birdid.com.br, certificado.vidaas.com.br, www.iti.gov.br
- Algumas funções: getBirdIdConfig, getVidaasConfig, sha256

### auditoria financeira

**client/src/pages/auditoria-financeira.tsx** — 876 B, 25 linhas, 1 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: AuditoriaFinanceira

### auth

**server/routes/settings.ts** — 26.2 KB, 637 linhas, 6 funções
- O que faz: "Auth"
- Usa: 🔊 Fala (TTS), 📝 Word, ⚖️ DJEN/CNJ/tribunal
- Fala com: www.googleapis.com
- Algumas funções: sanitizeKey, vozEdge, flushBlock, isSensitive, maskValue, localCfg

### auth jwt autenticação multi usuário com jwt

**server/routes/auth-jwt.ts** — 10.5 KB, 232 linhas, 3 funções
- O que faz: "* Auth JWT — Autenticação multi-usuário com JWT"
- Algumas funções: hashPassword, verifyPassword, sanitize

### avatar

**client/src/components/ui/avatar.tsx** — 1.4 KB, 51 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### b cacabug

**client/public/ferramentas/mini-sk/js/97b-cacabug.js** — 15.1 KB, 185 linhas, 22 funções
- O que faz: "========================================================================="
- Algumas funções: fs, E, script, carregar, converter, atual, onde, abrirEm, paraIA, pedidoConserto, procurar, itemProblema, aoVivo, pintar, problemaDe

### b cacador

**client/public/ferramentas/mini-sk/js/89b-cacador.js** — 15.2 KB, 123 linhas, 9 funções
- O que faz: "========================================================================="
- Usa: 📲 Instalável (PWA)
- Algumas funções: esconder, explicar, anotar, falou, diagnostico, pintarBotao, relatorio, pintar, abrir

### b eas

**client/public/ferramentas/mini-sk/js/96b-eas.js** — 24.0 KB, 330 linhas, 23 funções
- O que faz: "========================================================================="
- Fala com: expo.dev, api.expo.dev
- Algumas funções: fs, versaoBase, majorExpo, lerJson, conferir, add, corrigir, testarExpo, expoGQL, pegarNumero, gh, repoOf, guardarSegredo, enviarEGerar, ultimo
- 🚨 Tem marca da Replit (pode parar fora de lá).

### b ia flutuante

**client/public/ferramentas/mini-sk/js/99b-ia-flutuante.js** — 4.0 KB, 46 linhas, 5 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Algumas funções: iaAberta, pintar, alternar, criar, por

### b node

**client/public/ferramentas/mini-sk/js/86b-node.js** — 15.2 KB, 229 linhas, 18 funções
- O que faz: "========================================================================="
- Usa: 📲 Instalável (PWA)
- Fala com: cdn.jsdelivr.net
- Algumas funções: fs, ehSite, lacreLigado, registrarSW, ligarLacre, carregarScript, carregarCss, arvore, ligar, mostrarServidor, trazer, andar, status, teclas, build

### b publicar

**client/public/ferramentas/mini-sk/js/91b-publicar.js** — 11.4 KB, 127 linhas, 11 funções
- O que faz: "========================================================================="
- Usa: 📲 Instalável (PWA)
- Fala com: github.com
- Algumas funções: fs, hist, guardar, $, st, pintarHist, publicarSite, ondePegar, tudo, build, rodar

### b rotas

**client/public/ferramentas/mini-sk/js/98b-rotas.js** — 26.1 KB, 312 linhas, 35 funções
- O que faz: "========================================================================="
- Usa: 🤖 IA, 💾 Salva no aparelho
- Fala com: generativelanguage.googleapis.com
- Algumas funções: fs, E, semQuery, comParams, chave, casa, lev, metodoDe, rotasDoManual, mapear, metodoOk, prefixo, unicos, trocarNome, planoB

### backup do sk jurídico guarda e traz tudo o que o app salva no apare

**client/public/sk-backup.js** — 16.1 KB, 173 linhas, 24 funções
- O que faz: "💾 Backup do SK Jurídico (24/12) — guarda e traz TUDO o que o app salva no apare"
- Usa: 🐙 GitHub, 💾 Salva no aparelho, 📂 Abre arquivos
- Fala com: api.github.com
- Algumas funções: ehSegredo, b64, deb64, empacotar, desempacotar, abrir, bancos, juntar, restaurar, chaveDe, trancar, destrancar, gh, repo, utf8b64

### backup para o hd (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/backup-pc.html** ⭐ mais completa — 20.8 KB, 282 linhas, 24 funções
- O que faz: "Backup para o HD" — telas/seções: Como funciona · 1 · O que copiar → para onde · 2 · Copiando · ⭐ Backups salvos (para repetir com 1 toque) · 📜 Relatório — botões: 📂 Escolher pasta · 📂 Escolher no HD · 🔍 Ver o que vai copiar · ⏹ Parar · ⬇ Baixar o relatório · 💾 Copiar para o HD · ▶ Fazer de novo · ✕
- Usa: 💾 Salva no aparelho, 📲 Instalável (PWA)
- Algumas funções: desligar, rol, desligar, rol, $, humano, log, db, paresTodos, parGuardar, parApagar, permissao, pintarEscolhas, escolher, listar

**client/public/ferramentas/cacabug/ferramentas/backup-pc.js** — 19.9 KB, 3 linhas, 22 funções
- O que faz: "Backup para o HD" — telas/seções: Como funciona · 1 · O que copiar → para onde · 2 · Copiando · ⭐ Backups salvos (para repetir com 1 toque) · 📜 Relatório — botões: 📂 Escolher pasta · 📂 Escolher no HD · 🔍 Ver o que vai copiar · ⏹ Parar · ⬇ Baixar o relatório · 💾 Copiar para o HD · ▶ Fazer de novo · ✕
- Usa: 💾 Salva no aparelho
- Algumas funções: desligar, rol, $, humano, log, db, paresTodos, parGuardar, parApagar, permissao, pintarEscolhas, escolher, listar, lerRegistro, gravarRegistro

### badge

**client/src/components/ui/badge.tsx** — 1.1 KB, 38 linhas, 1 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: Badge

### banco (2 versões)

**client/public/ferramentas/mini-sk/js/87-banco.js** ⭐ mais completa — 33.6 KB, 315 linhas, 27 funções
- O que faz: "========================================================================="
- Usa: ☁️ Banco online, 💾 Salva no aparelho
- Fala com: cdn.jsdelivr.net, corsproxy.io, xxxx.supabase.co, api.supabase.com, xxxxxxxx.supabase.co
- Algumas funções: separar, nome, traduzir, ligarNeon, buscarSupa, ligarSupabase, local, esquemaLocal, rodarLocal, ehPerigosoLocal, esquema, regras, $, st, grade
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/mini-juridico/js/17-banco.js** — 11.4 KB, 127 linhas, 9 funções
- O que faz: "========================================================================="
- Usa: ☁️ Banco online
- Fala com: supabase.com
- Algumas funções: data, tabelas, linkSql, abrir, conferir, verLinhas, verConteudo, perguntar, clique

### banco de dados neon (4 versões)

**client/public/ferramentas/mini-sk/js/lib/ferr-embutidas.js** ⭐ mais completa — 1.7 MB, 3 linhas, 400 funções
- O que faz: "Banco de Dados (Neon)" — telas/seções: 🗄 Banco de Dados (Neon) v27/11 · ✋ Esse comando muda ou apaga dados · 🔬 Dissecador de Código · ' + E(titulo) + ' · 📋 Índice — botões: 🔌 Conectar · ⟳ · ⬇ Baixar tudo (backup) · 🔎 Reconhecer · 📐 Baixar o formato (esquema) · 🤖 Mandar o esquema para a IA · 🤖 Mandar TUDO (dados) para a IA · ◀ · ▶ · ⬇ CSV (Excel)
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 📄 PDF, 📝 Word, 🗜 ZIP, 🔎 OCR, 🐙 GitHub, 🧮 Cálculo judicial, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📷 Câmera, 📲 Instalável (PWA)
- Bibliotecas: pdf.js, JSZip, Tesseract, React, Tailwind, Firebase
- Fala com: cdn.jsdelivr.net, seu-usuario.github.io, stuartk.com, raw.github.com, github.com, stuk.github.io, api.github.com, raw.githubusercontent.com, api.groq.com, generativelanguage.googleapis.com, openrouter.ai, api.deepseek.com, api.anthropic.com, api.openai.com, openapi.monica.im, esm.sh, cdn.tailwindcss.com, unpkg.com, aistudio.google.com, dev.to, discuss.ai.google.dev, platform.monica.im, monica.im, nodejs.org, git-scm.com
- Algumas funções: vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown, $, E, mostrarModelo, st, traduzir
- 🔑 Tem chave ou senha ESCRITA no código — troque a chave e tire do arquivo antes de publicar.
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/laboratorio-sk/ferramentas/banco-neon.html** — 54.8 KB, 582 linhas, 45 funções
- O que faz: "Banco de Dados (Neon)" — telas/seções: 🗄 Banco de Dados (Neon) v27/11 · ✋ Esse comando muda ou apaga dados — botões: 🔌 Conectar · ⟳ · ⬇ Baixar tudo (backup) · 🔎 Reconhecer · 📐 Baixar o formato (esquema) · 🤖 Mandar o esquema para a IA · 🤖 Mandar TUDO (dados) para a IA · ◀ · ▶ · ⬇ CSV (Excel)
- Usa: 🎤 Ditado, 🧮 Cálculo judicial, ☁️ Banco online, 💾 Salva no aparelho, 📲 Instalável (PWA)
- Fala com: cdn.jsdelivr.net
- Algumas funções: desligar, rol, desligar, rol, vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown, $
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/mini-juridico/ferramentas/banco-neon.html** — 54.8 KB, 581 linhas, 45 funções
- O que faz: "Banco de Dados (Neon)" — telas/seções: 🗄 Banco de Dados (Neon) v27/11 · ✋ Esse comando muda ou apaga dados — botões: 🔌 Conectar · ⟳ · ⬇ Baixar tudo (backup) · 🔎 Reconhecer · 📐 Baixar o formato (esquema) · 🤖 Mandar o esquema para a IA · 🤖 Mandar TUDO (dados) para a IA · ◀ · ▶ · ⬇ CSV (Excel)
- Usa: 🎤 Ditado, 🧮 Cálculo judicial, ☁️ Banco online, 💾 Salva no aparelho, 📲 Instalável (PWA)
- Fala com: cdn.jsdelivr.net
- Algumas funções: desligar, rol, desligar, rol, vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown, $
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/cacabug/ferramentas/banco-neon.js** — 54.4 KB, 3 linhas, 43 funções
- O que faz: "Banco de Dados (Neon)" — telas/seções: 🗄 Banco de Dados (Neon) v27/11 · ✋ Esse comando muda ou apaga dados — botões: 🔌 Conectar · ⟳ · ⬇ Baixar tudo (backup) · 🔎 Reconhecer · 📐 Baixar o formato (esquema) · 🤖 Mandar o esquema para a IA · 🤖 Mandar TUDO (dados) para a IA · ◀ · ▶ · ⬇ CSV (Excel)
- Usa: 🎤 Ditado, 🧮 Cálculo judicial, ☁️ Banco online, 💾 Salva no aparelho
- Fala com: cdn.jsdelivr.net
- Algumas funções: vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown, $, E, mostrarModelo, st, traduzir
- 🚨 Tem marca da Replit (pode parar fora de lá).

### banco neon html

**client/public/ferramentas/mini-juridico/js/lib/ferr/banco-neon_html.js** — 53.4 KB, 3 linhas, 41 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🎤 Ditado, 🧮 Cálculo judicial, ☁️ Banco online, 💾 Salva no aparelho
- Fala com: cdn.jsdelivr.net
- Algumas funções: vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown, $, E, mostrarModelo, st, traduzir
- 🚨 Tem marca da Replit (pode parar fora de lá).

### base

**client/public/ferramentas/um-por-um/js/00-base.js** — 3.7 KB, 34 linhas, 1 funções
- O que faz: "00-base */"
- Usa: 💾 Salva no aparelho
- Algumas funções: abrirDB

### bd

**client/public/ferramentas/mini-juridico/js/19-bd.js** — 36.4 KB, 319 linhas, 32 funções
- O que faz: "========================================================================="
- Usa: ⚖️ DJEN/CNJ/tribunal, ☁️ Banco online
- Algumas funções: so, masc, conn, ligado, q, criarTabelas, fila, porFila, aplicar, mandar, esvaziar, normal, clientesLocais, acharCliente, djen

### biblioteca

**client/public/ferramentas/mini-juridico/js/55-biblioteca.js** — 12.5 KB, 87 linhas, 5 funções
- O que faz: "========================================================================="
- Usa: 📝 Word, 🧮 Cálculo judicial
- Algumas funções: $, montar, pintarModelos, pintarEmentas, acao

### blocos de esc r name

**client/public/ferramentas/mini-sk/js/94-fatiador.js** — 30.4 KB, 392 linhas, 36 funções
- O que faz: "Blocos de ' + esc(r.name) + '"
- Algumas funções: fs, lineStates, nameOfJs, splitByStarts, pullComments, splitJs, tryBase, short, splitCss, splitPy, splitMd, splitPlain, splitHtml, push, langOf

### breadcrumb

**client/src/components/ui/breadcrumb.tsx** — 2.6 KB, 116 linhas, 2 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: BreadcrumbSeparator, BreadcrumbEllipsis

### button

**client/src/components/ui/button.tsx** — 1.9 KB, 59 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### button group

**client/src/components/ui/button-group.tsx** — 2.2 KB, 84 linhas, 3 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: ButtonGroup, ButtonGroupText, ButtonGroupSeparator

### c criar com ia

**client/public/ferramentas/mini-sk/js/99c-criar-com-ia.js** — 5.8 KB, 78 linhas, 5 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Algumas funções: PEDIDO, perguntar, criar, botao, colocar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### c ferr dentro

**client/public/ferramentas/mini-sk/js/00c-ferr-dentro.js** — 4.2 KB, 48 linhas, 5 funções
- O que faz: "========================================================================="
- Algumas funções: baixar, tenta, campo, trocar, olhar

### c importar

**client/public/ferramentas/mini-sk/js/92c-importar.js** — 6.3 KB, 85 linhas, 4 funções
- O que faz: "========================================================================="
- Usa: 📂 Abre arquivos
- Algumas funções: fs, trazerProjetos, porMemoria, build

### c modularizar

**client/public/ferramentas/mini-sk/js/97c-modularizar.js** — 25.0 KB, 316 linhas, 34 funções
- O que faz: "========================================================================="
- Algumas funções: fs, E, dirDe, normalizar, juntarCaminho, relativo, externo, moverCss, fix, nomeLimpo, pad, linhas, idsDe, andar, declaradosNaHora

### c preparar

**client/public/ferramentas/mini-sk/js/96c-preparar.js** — 36.4 KB, 554 linhas, 26 funções
- O que faz: "========================================================================="
- Usa: 🎤 Ditado, 🗜 ZIP, ☁️ Banco online, 📷 Câmera
- Algumas funções: fs, lerJSON, raizPkg, permissoes, analisar, add, pastaDoBuild, nomeApp, idApp, receitaCap, criarCapacitor, MAIN_CJS, criarJanela, criarDesktop, receita
- 🚨 Tem marca da Replit (pode parar fora de lá).

### c projetos gh

**client/public/ferramentas/mini-sk/js/91c-projetos-gh.js** — 13.5 KB, 200 linhas, 20 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Algumas funções: fs, gh, lerPref, linkDe, sincDe, situacao, selo, botoes, locaisPorRepo, carregar, pesquisar, pintar, st, abrirRepo, enviarProjeto
- 🚨 Tem marca da Replit (pode parar fora de lá).

### c termux

**client/public/ferramentas/mini-sk/js/86c-termux.js** — 70.2 KB, 595 linhas, 54 funções
- O que faz: "========================================================================="
- Usa: 🔊 Fala (TTS)
- Fala com: cdn.jsdelivr.net
- Algumas funções: telaCheia, sair, tecla, volta, $, status, carregarScript, carregarCss, prepararTela, ir, escreverTela, enviar, tamanho, conectar, desconectar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### caça bug

**client/public/ferramentas/cacabug/index.html** — 12.2 KB, 155 linhas, 2 funções
- O que faz: "Caça-Bug" — botões: nenhum projeto · ← Voltar · 📥 Projeto · 💬 Chat · 💻 Terminal · 📌 Guardar · 📁 Projetos · 🩺 Diagnóstico · 🗂️ Organizar · 🧰 Ferramentas
- Usa: 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Algumas funções: desligar, rol
- 📎 Depende de arquivos .js separados (precisa deles junto).

### caça bug repo js o repositório do github como banco sk repo

**client/public/ferramentas/cacabug/js/48-repo.js** — 1.3 KB, 19 linhas, 1 funções
- O que faz: "Caça-Bug — 48-repo.js (05/12): ☁️ o repositório do GitHub como banco (SK_REPO)."
- Usa: 🗜 ZIP
- Algumas funções: dia

### caça bug service worker deixa instalar como app e abrir sem internet

**client/public/ferramentas/cacabug/sw.js** — 1.7 KB, 36 linhas, 0 funções
- O que faz: "Caça-Bug — service worker: deixa instalar como app e abrir sem internet."

### caça esquema sql

**client/public/ferramentas/cacabug/ferramentas/caca-sql.js** — 10.7 KB, 3 linhas, 8 funções
- O que faz: "🔍 Caça Esquema SQL" — telas/seções: 🔍 Caça Esquema SQL · 📄 ${caminho} — botões: 🗑️ Limpar e tentar outro ZIP · \n 📋 Copiar tudo\n
- Usa: 🗜 ZIP, ☁️ Banco online
- Bibliotecas: JSZip
- Algumas funções: processarZip, criarBloco, copiar, escapar, escaparHTML, mostrarStatus, inputs, escolhe

### cacador erros (2 versões)

**client/public/cacador-erros.js** ⭐ mais completa — 12.3 KB, 142 linhas, 11 funções
- O que faz: "========================================================================="
- Algumas funções: esconder, texto, anotar, explicar, buscarServidor, css, atualizarBotao, relatorio, esc, desenhar, montar

**server/cacador-erros.ts** — 3.4 KB, 62 linhas, 4 funções
- O que faz: "========================================================================="
- Algumas funções: esconder, texto, anotarErro, ligarCacador

### calculadora da sentença

**client/public/ferramentas/calculadora-sentenca.html** — 48.7 KB, 516 linhas, 47 funções
- O que faz: "Calculadora da Sentença" — telas/seções: 1) O processo · 2) Os critérios da sentença · 3) Os honorários · 4) Buscar os índices no Banco Central · Memória de cálculo — botões: 📂 Abrir o PDF da tabela do TJMG · ⬇ Buscar no Banco Central · ✍ Colar os dados à mão · Guardar estes dados · 🧮 Calcular · 📊 Planilha (.xls) · 📄 CSV · 📝 Word (.doc) · 🖨 PDF (imprimir) · 📋 Copiar o texto
- Usa: 📄 PDF, 🏦 Banco Central, ⚖️ DJEN/CNJ/tribunal, 🧮 Cálculo judicial, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: pdf.js
- Fala com: api.bcb.gov.br, cdnjs.cloudflare.com, dadosabertos.bcb.gov.br, www.tjmg.jus.br, www3.bcb.gov.br
- Algumas funções: desligar, rol, desligar, rol, $, num, brl, pct, ymDe, ymMais, ymLista, ymBR, dataBR, mesesEntre, esc

### calculadora de prazos

**client/public/ferramentas/mini-sk/js/lib/nome-por-dentro.js** — 5.1 KB, 59 linhas, 6 funções
- O que faz: "Calculadora de prazos"
- Algumas funções: Agenda, aleatorio, limpa, deDentro, sugerir, marca
- 🚨 Tem marca da Replit (pode parar fora de lá).

### calculadora de sentença modelo geral a

**client/public/ferramentas/mini-juridico/ferramentas/calculadora-sentenca.html** — 98.9 KB, 1410 linhas, 39 funções
- O que faz: "Calculadora de Sentença — Modelo Geral (v25/11-A)" — telas/seções: Auditoria Financeira — Calculadora de Sentença · Geral v25/11-A · 1) Dados do Caso · 2) Cenário A — Banco/Contrato · 3) Cenario B -- Sentenca/Juiz · 4) Honorários Sucumbenciais — botões: Usar taxas coladas · Converter Fatores · Limpar · 🔌 Buscar pela API externa · Calcular Auditoria · Buscar Taxas BCB · Exportar Word · Imprimir PDF · Baixar parecer (HTML) para o Juiz · Copiar Link
- Usa: 📄 PDF, 🏦 Banco Central, ⚖️ DJEN/CNJ/tribunal, 🧮 Cálculo judicial, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: pdf.js
- Fala com: api.exemplo.com.br, www.tjmg.jus.br, www3.bcb.gov.br, cdnjs.cloudflare.com, api.bcb.gov.br, dadosabertos.bcb.gov.br
- Algumas funções: desligar, rol, desligar, rol, setClock, ov, log, avisar, fmtBRL, fmtPct, fmtFator, toNum, parseDateBR, dateToYM, listMonths
- 🚨 Tem marca da Replit (pode parar fora de lá).

### calculadora sentenca html

**client/public/ferramentas/mini-juridico/js/lib/ferr/calculadora-sentenca_html.js** — 100.6 KB, 3 linhas, 35 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 📄 PDF, 🏦 Banco Central, ⚖️ DJEN/CNJ/tribunal, 🧮 Cálculo judicial, 💾 Salva no aparelho
- Bibliotecas: pdf.js
- Fala com: api.exemplo.com.br, www.tjmg.jus.br, www3.bcb.gov.br, cdnjs.cloudflare.com, api.bcb.gov.br, dadosabertos.bcb.gov.br
- Algumas funções: setClock, ov, log, avisar, fmtBRL, fmtPct, fmtFator, toNum, parseDateBR, dateToYM, listMonths, ymToLabel, mesNome, numU, anoU
- 🚨 Tem marca da Replit (pode parar fora de lá).

### calendar

**client/src/components/ui/calendar.tsx** — 7.4 KB, 214 linhas, 2 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: Calendar, CalendarDayButton

### card

**client/src/components/ui/card.tsx** — 1.8 KB, 77 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### carousel

**client/src/components/ui/carousel.tsx** — 6.1 KB, 261 linhas, 1 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: useCarousel

### catalogador de códigos

**client/public/ferramentas/cacabug/ferramentas/catalogador.js** — 121.7 KB, 3 linhas, 118 funções
- O que faz: "Catalogador de Códigos" — telas/seções: 🗂️ Catalogador de Códigos · 📦 1 · Colocar os códigos · 🔎 2 · O que tem aqui · 📄 3 · Plano (.md) — botões: 🧹 Começar de novo · ⬇ Baixar plano .md · 📋 Copiar tudo · 👀 Ver aqui · ' + esc(r) + ' (' + n + ')
- Usa: 🔊 Fala (TTS), 🎤 Ditado, 📄 PDF, 📝 Word, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📷 Câmera, 📲 Instalável (PWA), 🗺 Gráficos
- Bibliotecas: jsPDF, pdf.js, JSZip, mammoth, CodeMirror, Firebase
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).

### celular firme (2 versões)

**client/public/ferramentas/ai-studio/js/celular-firme.js** ⭐ mais completa — 3.5 KB, 61 linhas, 3 funções
- O que faz: "========================================================================="
- Algumas funções: estreito, arrumar, iniciar

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/celular-firme.js** — 3.5 KB, 61 linhas, 3 funções
- O que faz: "========================================================================="
- Algumas funções: estreito, arrumar, iniciar

### cesta de ideias

**client/public/ferramentas/cacabug/ferramentas/cesta-ideias.js** — 50.1 KB, 3 linhas, 54 funções
- O que faz: "Cesta de Ideias" — telas/seções: 🧺 Cesta de Ideias · 🎯 O app que eu quero · 🧩 Os códigos de onde tirar as ideias · 💾 Guardar e continuar depois · 📲 Virar app (PWA) — botões: 🎤 · 📱 Celular (APK/PWA) · 💻 PC (programa) · 📱💻 Os dois · 📎 Pôr códigos · 📋 Colar um código · 👁 Ver o pedido · 📦 Baixar pacote para o Claude · ⋯ · ✕
- Usa: 🎤 Ditado, 🗜 ZIP, 💾 Salva no aparelho, 📲 Instalável (PWA)
- Bibliotecas: pdf.js, JSZip, React, Tailwind
- Fala com: cdn.jsdelivr.net
- Algumas funções: $, aviso, abrirDB, guardar, ler, salvar, pintarOnde, carregarZip, novoId, porArquivos, tam, pintar, profundidades, blocosJS, tenta

### chat leve

**client/public/ferramentas/laboratorio-sk/ferramentas/chat-leve.html** — 56.6 KB, 468 linhas, 63 funções
- O que faz: "Chat Leve" — telas/seções: 💬 Chat Leve · PRONTOS (toque para usar) — botões: 📁 · 🗂 · ➕ · ⌨️ · 🔇 · ⚙️ · ❓ · ➤ Enviar · 🎤 · 🙌
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 🗜 ZIP, 🐙 GitHub, 💾 Salva no aparelho, 📂 Abre arquivos, 📷 Câmera, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: api.groq.com, openrouter.ai, generativelanguage.googleapis.com, api.github.com, cdnjs.cloudflare.com
- Algumas funções: desligar, rol, desligar, rol, $, aviso, chaves, provAtual, status, todos, nova, salvarConv, arquivarConv, desenharProntos, cliqueChip

### chave própria reconhece qualquer chave pelo começo dela prefixo

**client/src/lib/chaves.ts** — 3.8 KB, 65 linhas, 8 funções
- O que faz: "🔑 Chave própria: reconhece QUALQUER chave pelo começo dela (prefixo)."
- Usa: 🤖 IA, 💾 Salva no aparelho
- Fala com: generativelanguage.googleapis.com
- Algumas funções: lerExtras, gravarExtras, extrasParaTexto, textoParaExtras, detectar, aplicarChave, listarModelos, migrar

### checkbox

**client/src/components/ui/checkbox.tsx** — 1.0 KB, 29 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### checkpoints

**client/public/ferramentas/mini-sk/js/85-checkpoints.js** — 8.3 KB, 148 linhas, 13 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP, 💾 Salva no aparelho
- Algumas funções: fs, sizeOf, create, prune, list, restore, limpar, remove, diff, build, render, onClick, sec

### cirurgião de código

**client/public/ferramentas/cacabug/ferramentas/cirurgiao.js** — 219.3 KB, 3 linhas, 172 funções
- O que faz: "Cirurgião de Código 4.5" — telas/seções: 🩺 Cirurgião 4.5 · Abrir projeto · Resumo · Arquivos do projeto · Como usar — botões: ↩️ Devolver ao Mini SK · 📂 Abrir · 📂 Arquivos · 🔎 Detectar · 📄 Código · 🔀 Comparar · 📦 Dependências · 🧱 Recriar · 🤖 IA · 💾 Notas e Memória
- Usa: 🤖 IA, 🔊 Fala (TTS), 📄 PDF, 📝 Word, 🗜 ZIP, 🔎 OCR, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 🗺 Gráficos
- Bibliotecas: jsPDF, pdf.js, JSZip, Tesseract, mammoth, Chart.js, Tailwind, Bootstrap, highlight.js, Monaco, Supabase, Firebase
- Fala com: cdn.jsdelivr.net, unpkg.com, api.groq.com, generativelanguage.googleapis.com, api.openai.com, api.anthropic.com, openrouter.ai, openapi.monica.im, api.deepseek.com, api.x.ai, api.perplexity.ai, registry.npmjs.org, www.npmjs.com, esm.sh, pypi.org
- Algumas funções: $, $$, esc, fmtB, fmtN, usd, agora, pausa, tokensDe, extDe, decode, pareceBinario, inflate, lerZip, CRC
- 🚨 Tem marca da Replit (pode parar fora de lá).

### cirurgião jurídico correto

**client/public/ferramentas/cacabug/ferramentas/cirurgiao-juridico.js** — 28.3 KB, 3 linhas, 2 funções
- O que faz: "Cirurgião Jurídico - Correto" — telas/seções: ⚖️ Cirurgião Jurídico - Correto · 📥 Importar Projetos · Projeto A · Projeto B · 🐛 Detectar Bugs (Projeto A) — botões: 📥 Importar · 🐛 Bugs · 🔍 Comparar · 🔎 Pesquisar · 📊 Estrutura · 📋 Arquivos · 🔍 Ocultos · 🗑️ Limpar Tudo · 🔍 Escanear TUDO · 💡 Soluções
- Usa: 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Algumas funções: inputs, escolhe

### cível

**client/src/pages/templates-juridicos.tsx** — 39.4 KB, 1108 linhas, 5 funções
- O que faz: "── CÍVEL ───────────────────────────────────────────────────────────────────"
- Usa: 🧮 Cálculo judicial, 💾 Salva no aparelho
- Algumas funções: TemplatesJuridicosPage, selecionarTemplate, copiarTemplate, usarNoEditor, salvarDocTemplate
- 🔑 Tem chave ou senha ESCRITA no código — troque a chave e tire do arquivo antes de publicar.

### clientes

**client/public/ferramentas/mini-juridico/js/45-clientes.js** — 17.1 KB, 183 linhas, 20 funções
- O que faz: "========================================================================="
- Usa: 📝 Word, 🧮 Cálculo judicial, 💾 Salva no aparelho, 📂 Abre arquivos
- Algumas funções: $, abrirDB, req, todos, guardar, apagar, modelos, adv, dataExtenso, preencher, emHtml, montar, carregar, pintarLista, abrirFicha

### codigos

**client/public/ferramentas/mini-juridico/js/60-codigos.js** — 13.3 KB, 135 linhas, 16 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Algumas funções: $, humano, tipoDe, chaveDe, jaTem, tirarRepetidos, ant, playground, montar, guarda, carregar, pintar, abrir, modo, rodar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### colador de links (5 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/colador-links.html** ⭐ mais completa — 61.7 KB, 799 linhas, 44 funções
- O que faz: "Colador de Links" — telas/seções: 🔗 Colador de Links · ➕ Adicionar link · 📋 Seus links · 🧪 Meus Códigos · ➕ Guardar um código — botões: 📂 · 📋 · ↗ · ⛶ · ✕ · ← Anterior · Próximo → · 📌 Fixar como aba · 🔗 Links · 🧪 Códigos
- Usa: 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Fala com: bucolic-babka-4c12ea.netlify.app, hilarious-profiterole-c0c785.netlify.app, iridescent-speculoos-1db22c.netlify.app, phenomenal-caramel-18cdfe.netlify.app, bejewelled-bienenstitch-3f78dd.netlify.app, claude.ai, maikonadvogadomg-alt.github.io, jorgecaldeira62-gif.github.io, monica.im
- Algumas funções: desligar, rol, desligar, rol, uid, ler, gravar, nomeLista, nomeDe, pintar, ir, fixar, tirar, mover, recarregar

**client/public/ferramentas/mini-juridico/ferramentas/colador.html** — 61.7 KB, 799 linhas, 44 funções
- O que faz: "Colador de Links" — telas/seções: 🔗 Colador de Links · ➕ Adicionar link · 📋 Seus links · 🧪 Meus Códigos · ➕ Guardar um código — botões: 📂 · 📋 · ↗ · ⛶ · ✕ · ← Anterior · Próximo → · 📌 Fixar como aba · 🔗 Links · 🧪 Códigos
- Usa: 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Fala com: bucolic-babka-4c12ea.netlify.app, hilarious-profiterole-c0c785.netlify.app, iridescent-speculoos-1db22c.netlify.app, phenomenal-caramel-18cdfe.netlify.app, bejewelled-bienenstitch-3f78dd.netlify.app, claude.ai, maikonadvogadomg-alt.github.io, jorgecaldeira62-gif.github.io, monica.im
- Algumas funções: desligar, rol, desligar, rol, uid, ler, gravar, nomeLista, nomeDe, pintar, ir, fixar, tirar, mover, recarregar

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/colador.html** — 61.7 KB, 800 linhas, 44 funções
- O que faz: "Colador de Links" — telas/seções: 🔗 Colador de Links · ➕ Adicionar link · 📋 Seus links · 🧪 Meus Códigos · ➕ Guardar um código — botões: 📂 · 📋 · ↗ · ⛶ · ✕ · ← Anterior · Próximo → · 📌 Fixar como aba · 🔗 Links · 🧪 Códigos
- Usa: 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Fala com: bucolic-babka-4c12ea.netlify.app, hilarious-profiterole-c0c785.netlify.app, iridescent-speculoos-1db22c.netlify.app, phenomenal-caramel-18cdfe.netlify.app, bejewelled-bienenstitch-3f78dd.netlify.app, claude.ai, maikonadvogadomg-alt.github.io, jorgecaldeira62-gif.github.io, monica.im
- Algumas funções: desligar, rol, desligar, rol, uid, ler, gravar, nomeLista, nomeDe, pintar, ir, fixar, tirar, mover, recarregar

**client/public/ferramentas/colador.html** — 61.6 KB, 799 linhas, 44 funções
- O que faz: "Colador de Links" — telas/seções: 🔗 Colador de Links · ➕ Adicionar link · 📋 Seus links · 🧪 Meus Códigos · ➕ Guardar um código — botões: 📂 · 📋 · ↗ · ⛶ · ✕ · ← Anterior · Próximo → · 📌 Fixar como aba · 🔗 Links · 🧪 Códigos
- Usa: 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Fala com: bucolic-babka-4c12ea.netlify.app, hilarious-profiterole-c0c785.netlify.app, iridescent-speculoos-1db22c.netlify.app, phenomenal-caramel-18cdfe.netlify.app, bejewelled-bienenstitch-3f78dd.netlify.app, claude.ai, maikonadvogadomg-alt.github.io, jorgecaldeira62-gif.github.io, monica.im
- Algumas funções: desligar, rol, desligar, rol, uid, ler, gravar, nomeLista, nomeDe, pintar, ir, fixar, tirar, mover, recarregar

**client/public/ferramentas/cacabug/ferramentas/colador-links.js** — 61.9 KB, 3 linhas, 42 funções
- O que faz: "Colador de Links" — telas/seções: 🔗 Colador de Links · ➕ Adicionar link · 📋 Seus links · 🧪 Meus Códigos · ➕ Guardar um código — botões: 📂 · 📋 · ↗ · ⛶ · ✕ · ← Anterior · Próximo → · 📌 Fixar como aba · 🔗 Links · 🧪 Códigos
- Usa: 💾 Salva no aparelho, 📲 Instalável (PWA)
- Fala com: bucolic-babka-4c12ea.netlify.app, hilarious-profiterole-c0c785.netlify.app, iridescent-speculoos-1db22c.netlify.app, phenomenal-caramel-18cdfe.netlify.app, bejewelled-bienenstitch-3f78dd.netlify.app, claude.ai, maikonadvogadomg-alt.github.io, jorgecaldeira62-gif.github.io, monica.im
- Algumas funções: desligar, rol, uid, ler, gravar, nomeLista, nomeDe, pintar, ir, fixar, tirar, mover, recarregar, pintarJanela, iniciar

### colador html

**client/public/ferramentas/mini-juridico/js/lib/ferr/colador_html.js** — 60.5 KB, 3 linhas, 40 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 💾 Salva no aparelho, 📲 Instalável (PWA)
- Fala com: bucolic-babka-4c12ea.netlify.app, hilarious-profiterole-c0c785.netlify.app, iridescent-speculoos-1db22c.netlify.app, phenomenal-caramel-18cdfe.netlify.app, bejewelled-bienenstitch-3f78dd.netlify.app, claude.ai, maikonadvogadomg-alt.github.io, jorgecaldeira62-gif.github.io, monica.im
- Algumas funções: uid, ler, gravar, nomeLista, nomeDe, pintar, ir, fixar, tirar, mover, recarregar, pintarJanela, iniciar, montar, salvar

### colecionador de comandos (3 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/colecionador.html** ⭐ mais completa — 64.0 KB, 1675 linhas, 41 funções
- O que faz: "Colecionador de Comandos" — telas/seções: Comando · 📥 Colar resposta da IA · 📱 Passar para outro aparelho · ' + esc(i.titulo) + ' ' + esc(ONDE[i.onde] || ONDE.outro) + ' — botões: 🎤 · 📥 Colar resposta da IA · ＋ Novo · 💾 Guardar cópia · 📂 Abrir cópia · ＋ Mais um passo (comando seguinte) · Cancelar · ✅ Salvar · 📋 Colar do celular · ✂️ Separar os comandos
- Usa: 🎤 Ditado, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Fala com: www.d-project.com, www.opensource.org, www.denso-wave.com, ollama.com
- Algumas funções: desligar, rol, desligar, rol, req, QR8bitByte, QRBitBuffer, QRPolynomial, QRRSBlock, QRCode, $, esc, semAcento, uid, toast

**client/public/ferramentas/colecionador.html** — 63.9 KB, 1674 linhas, 41 funções
- O que faz: "Colecionador de Comandos" — telas/seções: Comando · 📥 Colar resposta da IA · 📱 Passar para outro aparelho · ' + esc(i.titulo) + ' ' + esc(ONDE[i.onde] || ONDE.outro) + ' — botões: 🎤 · 📥 Colar resposta da IA · ＋ Novo · 💾 Guardar cópia · 📂 Abrir cópia · ＋ Mais um passo (comando seguinte) · Cancelar · ✅ Salvar · 📋 Colar do celular · ✂️ Separar os comandos
- Usa: 🎤 Ditado, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Fala com: www.d-project.com, www.opensource.org, www.denso-wave.com, ollama.com
- Algumas funções: desligar, rol, desligar, rol, req, QR8bitByte, QRBitBuffer, QRPolynomial, QRRSBlock, QRCode, $, esc, semAcento, uid, toast

**client/public/ferramentas/cacabug/ferramentas/colecionador-comandos.js** — 66.3 KB, 3 linhas, 39 funções
- O que faz: "Colecionador de Comandos" — telas/seções: Comando · 📥 Colar resposta da IA · 📱 Passar para outro aparelho · ' + esc(i.titulo) + ' ' + esc(ONDE[i.onde] || ONDE.outro) + ' — botões: 🎤 · 📥 Colar resposta da IA · ＋ Novo · 💾 Guardar cópia · 📂 Abrir cópia · ＋ Mais um passo (comando seguinte) · Cancelar · ✅ Salvar · 📋 Colar do celular · ✂️ Separar os comandos
- Usa: 🎤 Ditado, 💾 Salva no aparelho
- Fala com: www.d-project.com, www.opensource.org, www.denso-wave.com, ollama.com
- Algumas funções: desligar, rol, req, QR8bitByte, QRBitBuffer, QRPolynomial, QRRSBlock, QRCode, $, esc, semAcento, uid, toast, ler, salvar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### colecionador de receitas (2 versões)

**client/public/ferramentas/colecionador-receitas.html** ⭐ mais completa — 23.5 KB, 242 linhas, 23 funções
- O que faz: "Colecionador de Receitas" — telas/seções: 📜 Colecionador de Receitas — botões: 🌓 · ⬆ Trazer o que colei · ⬇ Pacote para o AI Studio (.json) · 🗜 Todas como arquivos (.zip) · ☑ Marcar todas · 📋 Copiar o pedido · ✏ Nome · 📋 · ⬇ · 🗑
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Algumas funções: desligar, rol, desligar, rol, tipo, nomeDe, consertaJSON, deObjeto, deJSON, anda, deBlocos, ler, limpo, juntar, crc

**client/public/ferramentas/cacabug/ferramentas/colecionador-receitas.js** — 21.5 KB, 3 linhas, 19 funções
- O que faz: "Colecionador de Receitas" — telas/seções: 📜 Colecionador de Receitas — botões: 🌓 · ⬆ Trazer o que colei · ⬇ Pacote para o AI Studio (.json) · 🗜 Todas como arquivos (.zip) · ☑ Marcar todas · 📋 Copiar o pedido · ✏ Nome · 📋 · ⬇ · 🗑
- Usa: 🗜 ZIP, 💾 Salva no aparelho
- Algumas funções: tipo, nomeDe, consertaJSON, deObjeto, deJSON, anda, deBlocos, ler, limpo, juntar, crc, esc, gravar, aviso, arqDe

### collapsible

**client/src/components/ui/collapsible.tsx** — 329 B, 12 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### command

**client/src/components/ui/command.tsx** — 4.8 KB, 154 linhas, 2 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: CommandDialog, CommandShortcut

### comparador

**client/public/ferramentas/mini-sk/js/lib/suas/comparador.js** — 46.4 KB, 3 linhas, 37 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 📄 PDF, 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: jsPDF, pdf.js, JSZip
- Fala com: cdnjs.cloudflare.com
- Algumas funções: init, switchTab, setupDragDrop, loadZip, loadZipFile, normalPath, compareZips, renderList, showDiff, diffLines, esc, analyzeProject, analisarProjeto, analyzeComparison, renderAnalysis
- 🚨 Tem marca da Replit (pode parar fora de lá).

### comparador de versões (4 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/comparador.html** ⭐ mais completa — 127.6 KB, 392 linhas, 123 funções
- O que faz: "Comparador de Versões" — telas/seções: ⚖️ Comparador de Versões · 1 · Colocar TODAS as versões · 2 · Rotas de API: quem tem o quê · 3 · A tela chama, mas o servidor da base NÃO tem · 4 · Arquivos que existem em outras versões e faltam na base — botões: ⚖️ Comparar 2 versões · 🧩 Juntar várias versões · ✅ Marcar todos · ✅ Só os de código (.ts .tsx .js .json) · ⬜ Nenhum · 🧩 Montar a versão juntada (.zip) · ⬇ Baixar o relatório (.md) · ✕
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: desligar, rol, desligar, rol, s, u, o, h, A, n, s, n, f, s, n
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/comparador.html** — 127.5 KB, 391 linhas, 123 funções
- O que faz: "Comparador de Versões" — telas/seções: ⚖️ Comparador de Versões · 1 · Colocar TODAS as versões · 2 · Rotas de API: quem tem o quê · 3 · A tela chama, mas o servidor da base NÃO tem · 4 · Arquivos que existem em outras versões e faltam na base — botões: ⚖️ Comparar 2 versões · 🧩 Juntar várias versões · ✅ Marcar todos · ✅ Só os de código (.ts .tsx .js .json) · ⬜ Nenhum · 🧩 Montar a versão juntada (.zip) · ⬇ Baixar o relatório (.md) · ✕
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: desligar, rol, desligar, rol, s, u, o, h, A, n, s, n, f, s, n
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/comparador-versoes.html** — 109.2 KB, 186 linhas, 111 funções
- O que faz: "Comparador de Versões" — telas/seções: '+esc(k)+' — botões: 📋 Copiar a lista · 📋 Copiar o comando do Termux
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: desligar, rol, s, u, o, h, A, n, s, n, f, s, n, s, h

**client/public/ferramentas/cacabug/ferramentas/comparador-versoes.js** — 115.9 KB, 3 linhas, 115 funções
- O que faz: "Comparador de Versões" — telas/seções: ⚖️ Comparador de Versões · 1 · Escolher as duas versões · 2 · Quem é cada versão · 3 · O que mudou · Diferença — botões: ⬇ Baixar o relatório (.md)
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).

### comparador juridico

**client/src/pages/comparador-juridico.tsx** — 860 B, 25 linhas, 1 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: ComparadorJuridico

### comparar

**client/public/ferramentas/cacabug/js/60-comparar.js** — 16.0 KB, 244 linhas, 13 funções
- O que faz: "========================================================================="
- Usa: 🔊 Fala (TTS), 🎤 Ditado, 📄 PDF, 📝 Word, 🗜 ZIP, 🔎 OCR, ⚖️ DJEN/CNJ/tribunal, ☁️ Banco online, 💾 Salva no aparelho, 📷 Câmera, 📲 Instalável (PWA)
- Bibliotecas: jsPDF, pdf.js, JSZip, Tesseract, mammoth, Firebase
- Algumas funções: raizComum, indice, difLinhas, soEm, comparar, textoRelatorio, bloco, montar, html, det, ligar, verDiferenca, mostra
- 🚨 Tem marca da Replit (pode parar fora de lá).

### compat ts rotas que a tela do chama e que o servidor do não tinha

**server/routes/compat.ts** — 16.4 KB, 252 linhas, 13 funções
- O que faz: "* 🔧 compat.ts — rotas que a TELA do 1.7 chama e que o servidor do 1.7 não tinha"
- Usa: ⚖️ DJEN/CNJ/tribunal
- Fala com: comunicaapi.pje.jus.br, planilha.tramitacaointeligente.com.br
- Algumas funções: gravarLista, getDjenConfig, saveDjenConfig, gerarTokenJwt, obterToken, buscarPublicacoesDJEN, parseData, fmt, extrairDadosSessao, normalizarProcesso, dadosSimulados, addLog, salvarExec

### comunicacoes cnj

**client/src/pages/comunicacoes-cnj.tsx** — 17.4 KB, 403 linhas, 6 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: ⚖️ DJEN/CNJ/tribunal
- Fala com: comunicaapi.pje.jus.br
- Algumas funções: parseItem, ComunicacoesCnj, buscar, toggleExpand, formatDate, cleanTexto

### comunicacoes html

**client/public/ferramentas/mini-juridico/js/lib/ferr/comunicacoes_html.js** — 27.9 KB, 3 linhas, 26 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho
- Fala com: comunicaapi.pje.jus.br, wa.me
- Algumas funções: $, esc, PAI, carregarDados, iso, periodo, limpar, fData, parse, paraData, dd, sessao, soDig, lerClientes, cols

### comunicações processuais

**client/public/ferramentas/mini-juridico/ferramentas/comunicacoes.html** — 29.9 KB, 366 linhas, 30 funções
- O que faz: "Comunicações Processuais" — telas/seções: ⚖️ Comunicações Processuais · Advogados · Meio · Teor da comunicação — botões: 👤 Meus dados · Hoje · 7 dias · 30 dias · 90 dias · Escolher datas · 🔍 Buscar · Limpar · 💾 Guardar clientes · ⤓ Baixar .txt
- Usa: ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Fala com: comunicaapi.pje.jus.br, wa.me
- Algumas funções: desligar, rol, desligar, rol, $, esc, PAI, carregarDados, iso, periodo, limpar, fData, parse, paraData, dd

### config (2 versões)

**client/public/ferramentas/mini-juridico/js/80-config.js** ⭐ mais completa — 50.1 KB, 321 linhas, 24 funções
- O que faz: "========================================================================="
- Usa: 🤖 IA, 🔊 Fala (TTS), 📝 Word, 🧮 Cálculo judicial, 💾 Salva no aparelho, 📂 Abre arquivos
- Fala com: aistudio.google.com, console.groq.com, seunome.github.io, openrouter.ai, console.anthropic.com, platform.openai.com, platform.monica.im, openapi.monica.im, www.perplexity.ai
- Algumas funções: $, montar, pintarOutra, salvarO, pintarProv, salvarDr, preencherOl, olMsg, mostra, pega, rodarProg, $m, msg, ensina, manda
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/mini-sk/js/89-config.js** — 24.8 KB, 327 linhas, 22 funções
- O que faz: "========================================================================="
- Usa: 🤖 IA, ⚖️ DJEN/CNJ/tribunal, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos
- Fala com: api.deepseek.com, xxxx.supabase.co, seu-usuario.github.io
- Algumas funções: fs, extras, cofreLocal, aplicaCofre, auto, enviaProjeto, sincPlayground, setStatus, build, renderAll, renderConta, todasAsChaves, renderCofre, conteudoDoCofre, baixarCofre

### consulta corporativo

**client/src/pages/consulta-corporativo.tsx** — 19.5 KB, 479 linhas, 6 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: ConsultaCorporativo, formatCpf, searchAdvogado, searchMagistrados, copyToClipboard, formatAdvText

### consulta pdpj

**client/src/pages/consulta-pdpj.tsx** — 30.1 KB, 671 linhas, 9 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 💾 Salva no aparelho
- Algumas funções: ConsultaPdpj, formatCpf, baseBody, testConnection, fetchComunicacoes, fetchRepresentados, checkHabilitacao, fetchPessoa, copyJson

### consulta pdpj chave pem e token

**client/public/ferramentas/mini-juridico/ferramentas/token-pdpj.html** — 20.4 KB, 206 linhas, 23 funções
- O que faz: "Consulta PDPJ — chave PEM e token" — telas/seções: 🔐 Consulta PDPJ — chave PEM · 1. A chave PEM · 2. Configuração de acesso · 3. Consultar — botões: 🔐 Gerar token · 🧹 Tirar a chave · 📋 Copiar "Authorization: Bearer …" · 📋 Só o token · 📶 Conexão · ✉️ Comunicações · 👥 Representados · ✅ Habilitação · 🔎 Pessoa · ▶ Consultar
- Usa: ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Fala com: gateway.stg.cloud.pje.jus.br, domicilio-eletronico.pdpj.jus.br, gateway.cloud.pje.jus.br
- Algumas funções: desligar, rol, desligar, rol, $, ler, gravar, st, noPC, formatarPem, derLen, der, pkcs1para8, bytesDaChave, hasAlgOid
- 🚨 Tem marca da Replit (pode parar fora de lá).

### consulta processual

**client/src/pages/consulta-processual.tsx** — 28.8 KB, 656 linhas, 4 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho
- Algumas funções: formatDate, formatDateShort, formatProcessoNumber, ConsultaProcessual

### conta

**client/public/ferramentas/mini-sk/js/04-conta.js** — 1.5 KB, 25 linhas, 1 funções
- O que faz: "========================================================================="
- Usa: ☁️ Banco online, 💾 Salva no aparelho
- Algumas funções: nada

### conta neon

**client/public/ferramentas/mini-juridico/js/lib/conta-neon.js** — 27.1 KB, 246 linhas, 50 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho, 📲 Instalável (PWA)
- Algumas funções: ativa, conn, sessao, guardarSessao, traduzir, chamar, token, lista, pega, grava, trazerPrefs, mandarPrefs, b64, deB64, cadeado
- 🚨 Tem marca da Replit (pode parar fora de lá).

### conta no neon embutida igual à replit abriu em qualquer aparelho

**client/public/ferramentas/mini-juridico/js/conta-neon-embutida.js** — 1.2 KB, 16 linhas, 0 funções
- O que faz: "🐘 CONTA NO NEON EMBUTIDA (26/11) — igual à Replit: abriu em qualquer aparelho →"
- Usa: ☁️ Banco online, 💾 Salva no aparelho
- 🚨 Tem marca da Replit (pode parar fora de lá).

### context menu

**client/src/components/ui/context-menu.tsx** — 7.2 KB, 199 linhas, 1 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: ContextMenuShortcut

### conversa (2 versões)

**client/public/ferramentas/mini-juridico/js/40-conversa.js** ⭐ mais completa — 14.0 KB, 166 linhas, 13 funções
- O que faz: "========================================================================="
- Usa: 📝 Word
- Algumas funções: $, nova, montar, pintarAssunto, definirContexto, pintarContexto, listar, pintar, guardar, enviar, escutar, alternarModoVoz, pintarModo
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/mini-sk/js/93-conversa.js** — 10.6 KB, 144 linhas, 10 funções
- O que faz: "========================================================================="
- Algumas funções: codeScore, sniff, slug, parse, startBlock, indexMD, cercaMD, langMD, blocoMD, toTXT

### conversa celular (2 versões)

**client/public/ferramentas/ai-studio/js/conversa-celular.js** ⭐ mais completa — 6.5 KB, 86 linhas, 5 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Algumas funções: nomeDo, embrulhar, encurtar, botao, comecar

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/conversa-celular.js** — 6.5 KB, 86 linhas, 5 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Algumas funções: nomeDo, embrulhar, encurtar, botao, comecar

### conversar por voz comum ao ai studio e ao chat oficial (4 versões)

**client/public/ferramentas/mini-sk/js/lib/voz-conversa.js** ⭐ mais completa — 20.2 KB, 202 linhas, 29 funções
- O que faz: "🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/12)"
- Usa: 🤖 IA, 🎤 Ditado, 💾 Salva no aparelho, 📂 Abre arquivos, 📷 Câmera
- Fala com: api.groq.com, generativelanguage.googleapis.com
- Algumas funções: cfg, gravar, usarGravador, esc, SK, ehCaca, PCx, ACOES, saldoTexto, transcrever, escutar, fim, nivel, mandar, instalar

**client/public/ferramentas/ai-studio/js/voz-conversa.js** — 20.2 KB, 202 linhas, 29 funções
- O que faz: "🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/12)"
- Usa: 🤖 IA, 🎤 Ditado, 💾 Salva no aparelho, 📂 Abre arquivos, 📷 Câmera
- Fala com: api.groq.com, generativelanguage.googleapis.com
- Algumas funções: cfg, gravar, usarGravador, esc, SK, ehCaca, PCx, ACOES, saldoTexto, transcrever, escutar, fim, nivel, mandar, instalar

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/voz-conversa.js** — 20.2 KB, 202 linhas, 29 funções
- O que faz: "🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/12)"
- Usa: 🤖 IA, 🎤 Ditado, 💾 Salva no aparelho, 📂 Abre arquivos, 📷 Câmera
- Fala com: api.groq.com, generativelanguage.googleapis.com
- Algumas funções: cfg, gravar, usarGravador, esc, SK, ehCaca, PCx, ACOES, saldoTexto, transcrever, escutar, fim, nivel, mandar, instalar

**client/public/ferramentas/meu-chat/js/lib/voz-conversa.js** — 20.2 KB, 202 linhas, 29 funções
- O que faz: "🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/12)"
- Usa: 🤖 IA, 🎤 Ditado, 💾 Salva no aparelho, 📂 Abre arquivos, 📷 Câmera
- Fala com: api.groq.com, generativelanguage.googleapis.com
- Algumas funções: cfg, gravar, usarGravador, esc, SK, ehCaca, PCx, ACOES, saldoTexto, transcrever, escutar, fim, nivel, mandar, instalar

### conversor de imagem econômico (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/conversor-imagem.html** ⭐ mais completa — 15.6 KB, 476 linhas, 12 funções
- O que faz: "Conversor de Imagem Econômico" — telas/seções: 🖼️ Conversor de Imagem Econômico · 📁 1. Escolha a imagem · ⚙️ 2. Escolha o modo · 🚀 3. Processar · ✅ 4. Resultado — botões: 📝 Extrair Texto (OCR) · 🗜️ Comprimir Imagem · ✨ Ambos · ▶ Processar Imagem · 🗑️ Limpar · 📋 Copiar Texto · ⬇️ Baixar Imagem
- Usa: 🔎 OCR, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: Tesseract
- Fala com: cdn.jsdelivr.net
- Algumas funções: desligar, rol, carregarImagem, setModo, processar, fazerOCR, fazerComprimir, setProgresso, copiarTexto, baixarImagem, limpar, formatBytes

**client/public/ferramentas/cacabug/ferramentas/conversor-imagem.js** — 14.9 KB, 3 linhas, 10 funções
- O que faz: "Conversor de Imagem Econômico" — telas/seções: 🖼️ Conversor de Imagem Econômico · 📁 1. Escolha a imagem · ⚙️ 2. Escolha o modo · 🚀 3. Processar · ✅ 4. Resultado — botões: 📝 Extrair Texto (OCR) · 🗜️ Comprimir Imagem · ✨ Ambos · \n ▶ Processar Imagem\n · 🗑️ Limpar · 📋 Copiar Texto · ⬇️ Baixar Imagem
- Usa: 🔎 OCR, 📂 Abre arquivos
- Bibliotecas: Tesseract
- Fala com: cdn.jsdelivr.net
- Algumas funções: carregarImagem, setModo, processar, fazerOCR, fazerComprimir, setProgresso, copiarTexto, baixarImagem, limpar, formatBytes

### conversor de índices

**client/public/ferramentas/mini-juridico/ferramentas/conversor-indices.html** — 23.7 KB, 295 linhas, 23 funções
- O que faz: "Conversor de Índices" — telas/seções: Conversor de índices · 1. A tabela que você tem · Variação mensal · 2. Saída no formato do Bacen · 3. Conferir um valor (memória de cálculo) — botões: Converter · Limpar · CSV (data;valor) · JSON da API · Para colar no Excel · Copiar · Baixar arquivo · Copiar memória (para o Anexo)
- Usa: 🧮 Cálculo judicial, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Fala com: cdnjs.cloudflare.com
- Algumas funções: desligar, rol, desligar, rol, $, num, ano, mesDe, chave, fmtMes, br, ler, pos, lerColunasPorMes, proxMes

### conversor indices html

**client/public/ferramentas/mini-juridico/js/lib/ferr/conversor-indices_html.js** — 21.6 KB, 3 linhas, 19 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🧮 Cálculo judicial, 💾 Salva no aparelho
- Fala com: cdnjs.cloudflare.com
- Algumas funções: $, num, ano, mesDe, chave, fmtMes, br, ler, pos, lerColunasPorMes, proxMes, tipoAuto, converter, saida, d

### converter

**client/public/ferramentas/um-por-um/js/50-converter.js** — 8.1 KB, 28 linhas, 11 funções
- O que faz: "50-converter */"
- Usa: 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Algumas funções: TAM, nomeSaida, assinatura, pedido, codigoDe, linhas, guardar, preparar, desenhar, $, pacote

### converts ai generated plain text legal documents to properly formatted html

**client/src/lib/legal-formatter.ts** — 3.9 KB, 131 linhas, 2 funções
- O que faz: "* Converts AI-generated plain text (legal documents) to properly formatted HTML"
- Algumas funções: plainTextToLegalHtml, escapeHtml

### core (3 versões)

**client/public/ferramentas/cacabug/js/00-core.js** ⭐ mais completa — 9.0 KB, 151 linhas, 5 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho, 📂 Abre arquivos
- Algumas funções: modal, done, openDB, tx, reqP

**client/public/ferramentas/mini-sk/js/00-core.js** — 8.8 KB, 144 linhas, 5 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho, 📂 Abre arquivos
- Algumas funções: modal, done, openDB, tx, reqP

**client/public/ferramentas/mini-juridico/js/00-core.js** — 7.2 KB, 126 linhas, 2 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho, 📂 Abre arquivos
- Algumas funções: abrir, tx

### corretor

**client/public/ferramentas/mini-sk/js/lib/suas/corretor.js** — 17.1 KB, 3 linhas, 9 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Algumas funções: carregarArquivo, analisarECorrigir, injetarNoStyle, log, limparLog, copiarCorrigido, baixarCorrigido, setStatus, formatarTamanho

### corretor automático inteligente

**client/public/ferramentas/cacabug/ferramentas/corretor-auto.js** — 33.0 KB, 3 linhas, 22 funções
- O que faz: "Corretor Automático Inteligente" — telas/seções: 🔧 Corretor Automático Inteligente · 📊 Resumo de Correções · 🎯 Prioridade de Correção · 🔧 Todas as Correções Sugeridas · ✅ Aplicar Correções — botões: Selecionar ZIP · 📊 Visão Geral · 🔧 Correções · ✅ Aplicar Fixes · 👁️ Pré-visualização · ✅ Selecionar Tudo · ❌ Desselecionar Tudo · 🤖 Apenas Auto-fix · 🚀 Aplicar Selecionadas · \n ⬇️ Baixar ZIP com Correções\n
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: handleFile, generateFixes, generateJSFixes, getData, getData, generateJSONFixes, generateHTMLFixes, displayResults, switchTab, toggleFix, updateSelectedCount, selectAllFixes, deselectAllFixes, selectAutoFixes, applySelectedFixes
- 🚨 Tem marca da Replit (pode parar fora de lá).

### cria as tabelas no seu banco neon ou supabase coloque o endereço em database

**drizzle.config.ts** — 628 B, 9 linhas, 0 funções
- O que faz: "Cria as tabelas no seu banco (Neon ou Supabase): coloque o endereço em DATABASE_"
- Usa: ☁️ Banco online

### custom fontsize extension

**client/src/components/tiptap-editor.tsx** — 16.6 KB, 416 linhas, 2 funções
- O que faz: "── Custom FontSize extension ──────────────────────────────────────────────────"
- Algumas funções: parseExtraStyles, TipTapEditor

### d faxina

**client/public/ferramentas/mini-sk/js/97d-faxina.js** — 16.2 KB, 201 linhas, 22 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP, ☁️ Banco online, 📂 Abre arquivos
- Algumas funções: fs, E, mascarar, tam, ehTexto, precisaLer, ehLixo, deArquivo, dePasta, doProjeto, tirarRaiz, analisar, add, pega, build
- 🚨 Tem marca da Replit (pode parar fora de lá).

### d montar painel

**client/public/ferramentas/mini-sk/js/98d-montar-painel.js** — 7.1 KB, 79 linhas, 4 funções
- O que faz: "========================================================================="
- Algumas funções: secao, ligar, $, instalar

### da versão consertada funciona também quando o app está numa subpasta

**client/src/lib/queryClient.ts** — 2.3 KB, 76 linhas, 4 funções
- O que faz: "🔧 28/10 (da versão consertada): funciona também quando o app está numa subpasta"
- Algumas funções: resolveUrl, buscar, throwIfResNotOk, apiRequest

### dashboard de monitoramento projeto jurídico (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/dashboard-projeto.html** ⭐ mais completa — 30.8 KB, 1030 linhas, 7 funções
- O que faz: "Dashboard de Monitoramento - Projeto Jurídico" — telas/seções: 📊 Dashboard de Monitoramento — botões: 🔄 Atualizar · Selecionar ZIP · 📊 Visão Geral · ⚡ Performance · ❤️ Saúde · ⚠️ Alertas · 📈 Timeline · 📉 Analytics
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Algumas funções: desligar, rol, handleFile, analyzeProjectForMonitoring, updateDashboard, switchTab, refreshDashboard
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/cacabug/ferramentas/dashboard-projeto.js** — 31.2 KB, 3 linhas, 5 funções
- O que faz: "Dashboard de Monitoramento - Projeto Jurídico" — telas/seções: 📊 Dashboard de Monitoramento — botões: \n 🔄 Atualizar\n · Selecionar ZIP · 📊 Visão Geral · ⚡ Performance · ❤️ Saúde · ⚠️ Alertas · 📈 Timeline · 📉 Analytics
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: handleFile, analyzeProjectForMonitoring, updateDashboard, switchTab, refreshDashboard

### datajud html

**client/public/ferramentas/mini-juridico/js/lib/ferr/datajud_html.js** — 15.0 KB, 3 linhas, 14 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho
- Fala com: seu-site.netlify.app, api-publica.datajud.cnj.jus.br, scon.stj.jus.br, jurisprudencia.stf.jus.br, www5.tjmg.jus.br, pangeabnp.pdpj.jus.br, www.google.com
- Algumas funções: $, esc, ler, gravar, so, mascara, tribunal, chamar, dataBR, render, ultimaMov, paraBanco, consultar, lista

### desembrulhar

**client/public/ferramentas/cacabug/ferramentas/desembrulhar.js** — 23.1 KB, 3 linhas, 14 funções
- O que faz: "Desembrulhar" — telas/seções: ' + LB.esc(titulo) + ' · ' + esc(x.nome) + ' · ✅ Achei ' + achados.length + ' código(s) dentro de ' + esc(nome) + ' — botões: Cancelar · OK · ' + LB.esc(sim || 'Sim') + ' · Usar um .html do projeto escolhido · Fechar · ➕ Abrir todos como projeto · ⬇ Baixar todos (.zip) · 👁 ver · ⬇
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: P, ehHTML, pareceB64, deB64, tituloDe, procurarNoJS, op, andar, procurar, rec, desembrulhar, add, tela, rodar

### destravar html

**client/public/ferramentas/cacabug/ferramentas/destravar-html.js** — 107.8 KB, 3 linhas, 106 funções
- O que faz: "🔓 Destravar HTML" — telas/seções: 🔓 Destravar HTML — botões: 📥 Escolher HTML ou ZIP · 🧹 Limpar o cache daqui · ⬇ Baixar ' + saida.nome + ' · 📤 Mandar (WhatsApp, Arquivos…)
- Usa: 🗜 ZIP, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

### detector unificador de dependências

**client/public/ferramentas/cacabug/ferramentas/dependencias.js** — 33.2 KB, 3 linhas, 2 funções
- O que faz: "Detector + Unificador de Dependências" — telas/seções: 📦 Detector + Unificador de Dependências · 📁 Carregar Projeto · 📊 Informações · 🔍 Dependências Encontradas · 🔗 Unificar Dependências — botões: 📁 Upload · 🔍 Detectar · 🔗 Unificar · 🔄 Converter · 💾 Exportar · 🔍 Detectar Dependências · 🗑️ Limpar · 🔗 Unificar Agora · npm · pnpm
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: inputs, escolhe

### dialog

**client/src/components/ui/dialog.tsx** — 3.7 KB, 121 linhas, 2 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: DialogHeader, DialogFooter

### diff min

**client/public/ferramentas/cacabug/lib/diff.min.js** — 17.1 KB, 1 linhas, 38 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: t, d, w, e, i, L, f, n, c, x, p, m, C, n, o

### dissecador de código (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/dissecador.html** ⭐ mais completa — 29.0 KB, 321 linhas, 28 funções
- O que faz: "🔬 Dissecador de Código" — telas/seções: 🔬 Dissecador de Código · ' + E(titulo) + ' · 📋 Índice · 🧩 Blocos · ' + E(b.titulo) + ' L' + b.ini + '–L' + b.fim + ' — botões: Usar este código · 💾 Baixar análise · 🗜 Baixar blocos (ZIP) · 🗑 Outro arquivo · 📂 Escolher outro arquivo deste ZIP · 📋 Copiar · 💾 Salvar · 🤖 Explicar
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Algumas funções: desligar, rol, desligar, rol, $, E, aviso, baixar, tamanho, tipoDe, quemConversa, topoJ, abrirArquivo, abrirZip, carregar
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/cacabug/ferramentas/dissecador.js** — 28.2 KB, 3 linhas, 26 funções
- O que faz: "🔬 Dissecador de Código" — telas/seções: 🔬 Dissecador de Código · ' + E(titulo) + ' · 📋 Índice · 🧩 Blocos · ' + E(b.titulo) + ' L' + b.ini + '–L' + b.fim + ' — botões: Usar este código · 💾 Baixar análise · 🗜 Baixar blocos (ZIP) · 🗑 Outro arquivo · 📂 Escolher outro arquivo deste ZIP · 📋 Copiar · 💾 Salvar · 🤖 Explicar
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: $, E, aviso, baixar, tamanho, tipoDe, quemConversa, topoJ, abrirArquivo, abrirZip, carregar, gerarIndice, palavra, rastrear, dissecar

### dividir e juntar (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/dividir-juntar.html** ⭐ mais completa — 18.6 KB, 202 linhas, 18 funções
- O que faz: "✂️ Dividir e Juntar" — telas/seções: ✂️ Dividir e 🧩 Juntar · 🧩 Juntar um projeto num HTML único · ✂️ Dividir um HTML grande em pedaços · 📄 Cortar arquivo grande em partes · 🔗 Juntar partes num arquivo só — botões: 🧩 Projeto → 1 HTML · ✂️ 1 HTML → projeto · 📄 Arquivo grande → partes · 🔗 Partes → 1 arquivo · 📂 Escolher ZIP ou arquivos · 📂 Escolher o HTML · 📂 Escolher arquivo · 📂 Escolher partes ou ZIP
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Algumas funções: desligar, rol, desligar, rol, $, E, baixar, log, ext, b64, norm, lerProjeto, juntar, achar, dataUri
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/cacabug/ferramentas/dividir-juntar.js** — 17.5 KB, 3 linhas, 16 funções
- O que faz: "✂️ Dividir e Juntar" — telas/seções: ✂️ Dividir e 🧩 Juntar · 🧩 Juntar um projeto num HTML único · ✂️ Dividir um HTML grande em pedaços · 📄 Cortar arquivo grande em partes · 🔗 Juntar partes num arquivo só — botões: 🧩 Projeto → 1 HTML · ✂️ 1 HTML → projeto · 📄 Arquivo grande → partes · 🔗 Partes → 1 arquivo · 📂 Escolher ZIP ou arquivos · 📂 Escolher o HTML · 📂 Escolher arquivo · 📂 Escolher partes ou ZIP
- Usa: 🗜 ZIP, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Algumas funções: $, E, baixar, log, ext, b64, norm, lerProjeto, juntar, achar, dataUri, cssDentro, dividir, num, inputs

### documentos

**client/public/ferramentas/mini-juridico/js/50-documentos.js** — 8.8 KB, 86 linhas, 9 funções
- O que faz: "========================================================================="
- Usa: 📝 Word, 💾 Salva no aparelho
- Algumas funções: $, nomeArq, montar, casa, pintar, item, acao, backup, restaurar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### docx

**client/public/ferramentas/mini-juridico/js/35-docx.js** — 17.9 KB, 196 linhas, 17 funções
- O que faz: "========================================================================="
- Usa: 📝 Word, 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: schemas.openxmlformats.org, purl.org
- Algumas funções: X, tamanhoMeioPonto, run, runs, paragrafo, alinhamento, corpo, bloco, filhos, despeja, timbrados, gerarComModelo, gerar, parTimbre, escolher

### drawer

**client/src/components/ui/drawer.tsx** — 2.9 KB, 117 linhas, 3 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: Drawer, DrawerHeader, DrawerFooter

### drive

**client/public/ferramentas/mini-juridico/js/22-drive.js** — 5.5 KB, 87 linhas, 9 funções
- O que faz: "========================================================================="
- Fala com: www.googleapis.com, accounts.google.com
- Algumas funções: cfg, salvar, configurado, conectar, api, pasta, enviar, listar, baixar

### dropdown menu

**client/src/components/ui/dropdown-menu.tsx** — 7.4 KB, 202 linhas, 1 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: DropdownMenuShortcut

### e atalhos

**client/public/ferramentas/mini-sk/js/86e-atalhos.js** — 5.5 KB, 77 linhas, 5 funções
- O que faz: "========================================================================="
- Algumas funções: fs, pacotes, montar, pintar, pre
- 🚨 Tem marca da Replit (pode parar fora de lá).

### e exe python

**client/public/ferramentas/mini-sk/js/96e-exe-python.js** — 36.0 KB, 33 linhas, 2 funções
- O que faz: "========================================================================="
- Algumas funções: feitaPeloMiniSK, aplicar

### e ligar

**client/public/ferramentas/mini-sk/js/87e-ligar.js** — 26.4 KB, 276 linhas, 24 funções
- O que faz: "========================================================================="
- Usa: ☁️ Banco online, 💾 Salva no aparelho
- Fala com: cdn.jsdelivr.net, seu-usuario.github.io
- Algumas funções: lerJ, gravarJ, conexaoDono, ligacao, semBarra, nomeLimpo, normalizar, q, lit, gerarSQL, sqlTexto, T, lerSpec, gravarSpec, iaDesenha

### e titulo r nome (3 versões)

**client/public/ferramentas/ai-studio/js/juridico-motor.js** ⭐ mais completa — 14.1 KB, 179 linhas, 12 funções
- O que faz: "' + e(titulo(r, nome)) + '"
- Usa: 📝 Word, 🗜 ZIP
- Bibliotecas: pdf.js, JSZip
- Fala com: cdn.jsdelivr.net, cdnjs.cloudflare.com
- Algumas funções: lerPdf, lerDocx, dataBr, fd, escRe, trecho, organizar, limpar, titulo, paraIA, textoLimpo, paginaHtml

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/juridico-motor.js** — 14.1 KB, 179 linhas, 12 funções
- O que faz: "' + e(titulo(r, nome)) + '"
- Usa: 📝 Word, 🗜 ZIP
- Bibliotecas: pdf.js, JSZip
- Fala com: cdn.jsdelivr.net, cdnjs.cloudflare.com
- Algumas funções: lerPdf, lerDocx, dataBr, fd, escRe, trecho, organizar, limpar, titulo, paraIA, textoLimpo, paginaHtml

**client/public/ferramentas/mini-sk/js/lib/oficina-motor.js** — 13.9 KB, 178 linhas, 12 funções
- O que faz: "' + e(titulo(r, nome)) + '"
- Usa: 📝 Word, 🗜 ZIP
- Bibliotecas: pdf.js, JSZip
- Fala com: cdn.jsdelivr.net, cdnjs.cloudflare.com
- Algumas funções: lerPdf, lerDocx, dataBr, fd, escRe, trecho, organizar, limpar, titulo, paraIA, textoLimpo, paginaHtml

### economico

**client/public/ferramentas/meu-chat/js/81-economico.js** — 3.8 KB, 47 linhas, 7 funções
- O que faz: "========================================================================="
- Algumas funções: $, ligado, quantas, sistema, encurtar, tokens, oQueVai

### editor

**client/public/ferramentas/mini-sk/js/40-editor.js** — 12.3 KB, 261 linhas, 16 funções
- O que faz: "========================================================================="
- Algumas funções: fs, build, applyPrefs, paint, paintSoon, syncScroll, renderTabs, updateStatus, open, close, showEmpty, onInput, insertText, onKey, goToLinePrompt

### editor projeto terminal ai studio (2 versões)

**client/public/ferramentas/ai-studio/js/editor-projeto.js** ⭐ mais completa — 16.1 KB, 183 linhas, 21 funções
- O que faz: "💻 Editor ↔ Projeto ↔ Terminal — AI Studio (04/12)"
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: $, toast, _pausa, _aviso, _grande, langDe, tirarPastaDeFora, lerArquivos, doCacaBug, carregarNoEditor, projetoDasAbas, rodar, baixarZip, noTerminal, trazerDoPC

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/editor-projeto.js** — 16.1 KB, 183 linhas, 21 funções
- O que faz: "💻 Editor ↔ Projeto ↔ Terminal — AI Studio (04/12)"
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: $, toast, _pausa, _aviso, _grande, langDe, tirarPastaDeFora, lerArquivos, doCacaBug, carregarNoEditor, projetoDasAbas, rodar, baixarZip, noTerminal, trazerDoPC

### ementas

**client/src/pages/ementas.tsx** — 7.4 KB, 152 linhas, 4 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: Ementas, openNew, openEdit, handleSubmit

### empty

**client/src/components/ui/empty.tsx** — 2.3 KB, 105 linhas, 6 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: Empty, EmptyHeader, EmptyMedia, EmptyTitle, EmptyDescription, EmptyContent

### entrada

**client/public/ferramentas/mini-juridico/js/14-entrada.js** — 14.2 KB, 143 linhas, 9 funções
- O que faz: "========================================================================="
- Usa: ☁️ Banco online, 💾 Salva no aparelho
- Fala com: xxxx.supabase.co
- Algumas funções: conferirEmail, dentro, dentro, comConta, precisa, mostrar, msg, campos, recuperacao
- 🚨 Tem marca da Replit (pode parar fora de lá).

### esc nome

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98-combinar.js** — 18.5 KB, 218 linhas, 20 funções
- O que faz: "' + esc(nome) + '"
- Usa: 🔊 Fala (TTS), 🎤 Ditado, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip
- Algumas funções: parse, op, nomesDoPadrao, usos, andar, explicar, idsUsados, scriptsDe, lerTudo, NAVEGADOR, resolver, fichaMD, linha, htmlDosProjetos, montar

### esc sozinho markdown

**client/public/ferramentas/mini-sk/js/60-preview.js** — 26.6 KB, 380 linhas, 36 funções
- O que faz: "' + esc(sozinho || 'Markdown') + '"
- Usa: 💾 Salva no aparelho
- Algumas funções: fs, build, onClick, applySize, setupGrip, end, htmlFiles, pickTarget, fillSelect, isExternal, resolve, revokeAll, mk, mkPage, fileURL

### escritorio

**client/src/pages/escritorio.tsx** — 18.3 KB, 359 linhas, 11 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 💾 Salva no aparelho
- Algumas funções: EscritorioPage, authHeaders, checkAuth, loadPerfil, loadUsuarios, handleLogin, handleRegistro, handleLogout, handleSalvarPerfil, handleNovoUsuario, handleDesativarUsuario

### estilos jurídicos canônicos (2 versões)

**client/src/pages/legal-assistant.tsx** ⭐ mais completa — 252.6 KB, 5480 linhas, 48 funções
- O que faz: "─── ESTILOS JURÍDICOS CANÔNICOS ────────────────────────────────────────────"
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 📝 Word, ⚖️ DJEN/CNJ/tribunal, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Fala com: datajud-wiki.cnj.jus.br, www.perplexity.ai, api.openai.com, api.together.xyz, api.groq.com, console.groq.com, aistudio.google.com, perplexity.ai, platform.openai.com, openrouter.ai, elevenlabs.io, huggingface.co, together.ai
- Algumas funções: LegalAssistant, updateFormat, handler, iniciarDitado, refreshDemoKeyStatus, startMic, resetPromptTplForm, openNewPromptTpl, openEditPromptTpl, savePromptTpl, copyPromptTplToClipboard, resetDocTplForm, openNewDocTpl, openEditDocTpl, saveDocTpl
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/src/pages/jurisprudencia.tsx** — 164.3 KB, 3837 linhas, 41 funções
- O que faz: "─── ESTILOS JURÍDICOS CANÔNICOS ────────────────────────────────────────────"
- Usa: 🔊 Fala (TTS), 🎤 Ditado, 📝 Word, ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Fala com: datajud-wiki.cnj.jus.br
- Algumas funções: Jurisprudencia, updateFormat, handler, resetPromptTplForm, openNewPromptTpl, openEditPromptTpl, savePromptTpl, copyPromptTplToClipboard, resetDocTplForm, openNewDocTpl, openEditDocTpl, saveDocTpl, handleDocxTemplateUpload, loadFromHistory, resetModelForm

### estúdio de histórias (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/index.html** ⭐ mais completa — 14.3 KB, 225 linhas, 4 funções
- O que faz: "Estúdio de Histórias" — telas/seções: 📝 Conte o caso · 🎬 Roteiro · 🎙️ Voz · 🖼️ Imagens · 🎞️ Montar o vídeo — botões: ➕ · 🎤 Falar · 🪄 Só o roteiro (eu faço o resto) · ➕ Cena · 📋 Copiar roteiro · ⬇ Roteiro em .txt · ▶ Ouvir 10 segundos · 📂 Escolher a música · 🎬 Montar o vídeo · 🔎 Achar o Ollama e os modelos
- Usa: 🤖 IA, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Fala com: api.deepseek.com
- Algumas funções: desligar, rol, desligar, rol
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/index.html** — 14.3 KB, 225 linhas, 4 funções
- O que faz: "Estúdio de Histórias" — telas/seções: 📝 Conte o caso · 🎬 Roteiro · 🎙️ Voz · 🖼️ Imagens · 🎞️ Montar o vídeo — botões: ➕ · 🎤 Falar · 🪄 Só o roteiro (eu faço o resto) · ➕ Cena · 📋 Copiar roteiro · ⬇ Roteiro em .txt · ▶ Ouvir 10 segundos · 📂 Escolher a música · 🎬 Montar o vídeo · 🔎 Achar o Ollama e os modelos
- Usa: 🤖 IA, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Fala com: api.deepseek.com
- Algumas funções: desligar, rol, desligar, rol
- 📎 Depende de arquivos .js separados (precisa deles junto).

### estúdio de histórias arrumar js arrumar tudo faxina (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/75-arrumar.js** ⭐ mais completa — 4.0 KB, 45 linhas, 5 funções
- O que faz: "Estúdio de Histórias — 75-arrumar.js: 🧰 Arrumar tudo / 🧹 Faxina."
- Algumas funções: msg, rodar, ensina, manda, espera

**client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/75-arrumar.js** — 4.0 KB, 45 linhas, 5 funções
- O que faz: "Estúdio de Histórias — 75-arrumar.js: 🧰 Arrumar tudo / 🧹 Faxina."
- Algumas funções: msg, rodar, ensina, manda, espera

### estúdio de histórias base js peças comuns banco no aparelho avisos abas (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/00-base.js** ⭐ mais completa — 4.5 KB, 95 linhas, 3 funções
- O que faz: "Estúdio de Histórias — 00-base.js: peças comuns (banco no aparelho, avisos, abas"
- Usa: 💾 Salva no aparelho
- Algumas funções: db, op, f

**client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/00-base.js** — 4.5 KB, 95 linhas, 3 funções
- O que faz: "Estúdio de Histórias — 00-base.js: peças comuns (banco no aparelho, avisos, abas"
- Usa: 💾 Salva no aparelho
- Algumas funções: db, op, f

### estúdio de histórias caso js contar o caso falando ou escrevendo e pedir (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/20-caso.js** ⭐ mais completa — 15.2 KB, 181 linhas, 4 funções
- O que faz: "Estúdio de Histórias — 20-caso.js: contar o caso (falando ou escrevendo) e pedir"
- Usa: 🎤 Ditado
- Algumas funções: parar, sistema, roteiroModelo, passo

**client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/20-caso.js** — 15.2 KB, 181 linhas, 4 funções
- O que faz: "Estúdio de Histórias — 20-caso.js: contar o caso (falando ou escrevendo) e pedir"
- Usa: 🎤 Ditado
- Algumas funções: parar, sistema, roteiroModelo, passo

### estúdio de histórias config js chave da ia e projeto (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/70-config.js** ⭐ mais completa — 7.4 KB, 92 linhas, 7 funções
- O que faz: "Estúdio de Histórias — 70-config.js: chave da IA e projeto. */"
- Usa: 🤖 IA
- Fala com: api.deepseek.com
- Algumas funções: mostrar, baseOllama, mostrarOllama, gravar, pinta, add, ping

**client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/70-config.js** — 7.4 KB, 92 linhas, 7 funções
- O que faz: "Estúdio de Histórias — 70-config.js: chave da IA e projeto. */"
- Usa: 🤖 IA
- Fala com: api.deepseek.com
- Algumas funções: mostrar, baseOllama, mostrarOllama, gravar, pinta, add, ping

### estúdio de histórias ia js chama a ia gemini groq openrouter ou compatí (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/10-ia.js** ⭐ mais completa — 5.4 KB, 73 linhas, 1 funções
- O que faz: "Estúdio de Histórias — 10-ia.js: chama a IA (Gemini, Groq, OpenRouter ou compatí"
- Usa: 🤖 IA
- Fala com: api.groq.com, openrouter.ai, openapi.monica.im, api.perplexity.ai, corsproxy.io, generativelanguage.googleapis.com
- Algumas funções: buscar

**client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/10-ia.js** — 5.4 KB, 73 linhas, 1 funções
- O que faz: "Estúdio de Histórias — 10-ia.js: chama a IA (Gemini, Groq, OpenRouter ou compatí"
- Usa: 🤖 IA
- Fala com: api.groq.com, openrouter.ai, openapi.monica.im, api.perplexity.ai, corsproxy.io, generativelanguage.googleapis.com
- Algumas funções: buscar

### estúdio de histórias imagens ia js criar imagens com ia adaptadas ao caso (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/52-imagens-ia.js** ⭐ mais completa — 4.1 KB, 64 linhas, 2 funções
- O que faz: "Estúdio de Histórias — 52-imagens-ia.js: criar imagens com IA, adaptadas ao caso"
- Usa: 🤖 IA
- Fala com: generativelanguage.googleapis.com, image.pollinations.ai
- Algumas funções: cfg, promptDaCena

**client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/52-imagens-ia.js** — 4.1 KB, 64 linhas, 2 funções
- O que faz: "Estúdio de Histórias — 52-imagens-ia.js: criar imagens com IA, adaptadas ao caso"
- Usa: 🤖 IA
- Fala com: generativelanguage.googleapis.com, image.pollinations.ai
- Algumas funções: cfg, promptDaCena

### estúdio de histórias imagens js uma imagem para cada cena criada com ia o (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/50-imagens.js** ⭐ mais completa — 6.9 KB, 104 linhas, 4 funções
- O que faz: "Estúdio de Histórias — 50-imagens.js: uma imagem para cada cena (criada com IA o"
- Fala com: www.pexels.com, pixabay.com
- Algumas funções: painel, pintar, reduzir, porImagem

**client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/50-imagens.js** — 6.9 KB, 104 linhas, 4 funções
- O que faz: "Estúdio de Histórias — 50-imagens.js: uma imagem para cada cena (criada com IA o"
- Fala com: www.pexels.com, pixabay.com
- Algumas funções: painel, pintar, reduzir, porImagem

### estúdio de histórias inicio js abre o último projeto e liga as abas (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/90-inicio.js** ⭐ mais completa — 2.1 KB, 37 linhas, 4 funções
- O que faz: "Estúdio de Histórias — 90-inicio.js: abre o último projeto e liga as abas. */"
- Usa: 📲 Instalável (PWA)
- Algumas funções: lista, abrir, novo, iniciar

**client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/90-inicio.js** — 2.1 KB, 37 linhas, 4 funções
- O que faz: "Estúdio de Histórias — 90-inicio.js: abre o último projeto e liga as abas. */"
- Usa: 📲 Instalável (PWA)
- Algumas funções: lista, abrir, novo, iniciar

### estúdio de histórias musica js música de fundo criada pelo próprio app co (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/46-musica.js** ⭐ mais completa — 6.4 KB, 96 linhas, 4 funções
- O que faz: "Estúdio de Histórias — 46-musica.js: música de fundo criada pelo próprio app, co"
- Algumas funções: nota, sala, tom, piano

**client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/46-musica.js** — 6.4 KB, 96 linhas, 4 funções
- O que faz: "Estúdio de Histórias — 46-musica.js: música de fundo criada pelo próprio app, co"
- Algumas funções: nota, sala, tom, piano

### estúdio de histórias roteiro js ver e mudar as cenas do roteiro (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/30-roteiro.js** ⭐ mais completa — 3.8 KB, 57 linhas, 2 funções
- O que faz: "Estúdio de Histórias — 30-roteiro.js: ver e mudar as cenas do roteiro. */"
- Algumas funções: pintar, textoRoteiro

**client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/30-roteiro.js** — 3.8 KB, 57 linhas, 2 funções
- O que faz: "Estúdio de Histórias — 30-roteiro.js: ver e mudar as cenas do roteiro. */"
- Algumas funções: pintar, textoRoteiro

### estúdio de histórias som js deixar a voz gravada limpa e de locutor tud (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/42-som.js** ⭐ mais completa — 8.8 KB, 146 linhas, 6 funções
- O que faz: "Estúdio de Histórias — 42-som.js: deixar a voz gravada limpa e "de locutor" (tud"
- Algumas funções: fft, tirarRuido, aparar, salaImpulso, f, t

**client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/42-som.js** — 8.8 KB, 146 linhas, 6 funções
- O que faz: "Estúdio de Histórias — 42-som.js: deixar a voz gravada limpa e "de locutor" (tud"
- Algumas funções: fft, tirarRuido, aparar, salaImpulso, f, t

### estúdio de histórias video js junta voz imagens legenda e grava o víde (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/60-video.js** ⭐ mais completa — 15.3 KB, 255 linhas, 14 funções
- O que faz: "Estúdio de Histórias — 60-video.js: junta voz + imagens + legenda e grava o víde"
- Algumas funções: palavras, durSemVoz, resumo, opcoesMusica, climaEscolhido, pedacosLegenda, tokensEnfase, desenharLegenda, desenharImagem, escurecerBaixo, desenharTitulo, tipoVideo, aviso, quadro

**client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/60-video.js** — 15.3 KB, 255 linhas, 14 funções
- O que faz: "Estúdio de Histórias — 60-video.js: junta voz + imagens + legenda e grava o víde"
- Algumas funções: palavras, durSemVoz, resumo, opcoesMusica, climaEscolhido, pedacosLegenda, tokensEnfase, desenharLegenda, desenharImagem, escurecerBaixo, desenharTitulo, tipoVideo, aviso, quadro

### estúdio de histórias voz clonada js a sua voz falando qualquer texto n (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/47-voz-clonada.js** ⭐ mais completa — 7.6 KB, 102 linhas, 1 funções
- O que faz: "Estúdio de Histórias — 47-voz-clonada.js: 🧬 a SUA voz falando qualquer texto (n"
- Usa: 📷 Câmera
- Algumas funções: status

**client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/47-voz-clonada.js** — 7.6 KB, 102 linhas, 1 funções
- O que faz: "Estúdio de Histórias — 47-voz-clonada.js: 🧬 a SUA voz falando qualquer texto (n"
- Usa: 📷 Câmera
- Algumas funções: status

### estúdio de histórias voz ia js outras vozes para narrar (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/44-voz-ia.js** ⭐ mais completa — 12.5 KB, 203 linhas, 1 funções
- O que faz: "Estúdio de Histórias — 44-voz-ia.js: outras vozes para narrar."
- Usa: 🤖 IA, 🔊 Fala (TTS)
- Fala com: generativelanguage.googleapis.com
- Algumas funções: cfg

**client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/44-voz-ia.js** — 12.5 KB, 203 linhas, 1 funções
- O que faz: "Estúdio de Histórias — 44-voz-ia.js: outras vozes para narrar."
- Usa: 🤖 IA, 🔊 Fala (TTS)
- Fala com: generativelanguage.googleapis.com
- Algumas funções: cfg

### estúdio de histórias voz js quem narra cada cena (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/js/40-voz.js** ⭐ mais completa — 27.8 KB, 386 linhas, 27 funções
- O que faz: "Estúdio de Histórias — 40-voz.js: quem narra cada cena."
- Usa: 🔊 Fala (TTS), 📷 Câmera
- Algumas funções: limparUrls, modo, receita, autoMelhorar, porAudio, melhorarCena, voltarOriginal, painel, statusFrancisco, pintar, pararFluxo, tipoAudio, gravar, escolherArquivos, vozBoa

**client/public/ferramentas/mini-juridico/ferramentas/estudio-historias/js/40-voz.js** — 27.8 KB, 386 linhas, 27 funções
- O que faz: "Estúdio de Histórias — 40-voz.js: quem narra cada cena."
- Usa: 🔊 Fala (TTS), 📷 Câmera
- Algumas funções: limparUrls, modo, receita, autoMelhorar, porAudio, melhorarCena, voltarOriginal, painel, statusFrancisco, pintar, pararFluxo, tipoAudio, gravar, escolherArquivos, vozBoa

### estudio historias

**client/public/ferramentas/mini-juridico/js/lib/ferr/estudio-historias.js** — 152.5 KB, 3 linhas, 85 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 💾 Salva no aparelho, 📷 Câmera, 📲 Instalável (PWA)
- Fala com: api.deepseek.com, api.groq.com, openrouter.ai, openapi.monica.im, api.perplexity.ai, corsproxy.io, generativelanguage.googleapis.com, image.pollinations.ai, www.pexels.com, pixabay.com
- Algumas funções: db, op, f, buscar, parar, sistema, roteiroModelo, passo, pintar, textoRoteiro, fft, tirarRuido, aparar, salaImpulso, f

### expo core (2 versões)

**client/public/ferramentas/mini-sk/js/lib/expo-core.js** ⭐ mais completa — 15.7 KB, 208 linhas, 11 funções
- O que faz: "========================================================================="
- Usa: 📷 Câmera
- Fala com: expo.dev, u.expo.dev
- Algumas funções: json, raizDe, slugDe, ler, permissoes, tem, consertar, existe, tirarImg, limpa, base
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/cacabug/js/lib/expo-core.js** — 13.9 KB, 192 linhas, 11 funções
- O que faz: "========================================================================="
- Usa: 📷 Câmera
- Fala com: expo.dev, u.expo.dev
- Algumas funções: json, raizDe, slugDe, ler, permissoes, tem, consertar, existe, tirarImg, limpa, base
- 🚨 Tem marca da Replit (pode parar fora de lá).

### extra routes migrated from zip2 routes ts

**server/routes/extra.ts** — 58.8 KB, 1154 linhas, 10 funções
- O que faz: "* Extra routes migrated from ZIP2/routes.ts"
- Usa: 📝 Word, 🗜 ZIP, ⚖️ DJEN/CNJ/tribunal
- Bibliotecas: mammoth
- Fala com: gateway.stg.cloud.pje.jus.br, api-publica.datajud.cnj.jus.br, gateway.cloud.pje.jus.br, domicilio-eletronico.pdpj.jus.br, hcomunicaapi.cnj.jus.br, comunicaapi.pje.jus.br, cna.oab.org.br, api.dje.tjmg.jus.br, planilha.tramitacaointeligente.com.br, github.com, seu-dominio.com.br
- Algumas funções: detectTribunalFromNumber, formatPemKey, generatePdpjToken, pdpjFetch, tentar, parseInlineRuns, htmlToDocxParagraphs, substituiVariaveis, pad, tramFetch

### extração ordenada por coordenadas y x resolve o problema de colunas misturadas

**client/src/pages/previdenciario.tsx** — 40.4 KB, 770 linhas, 16 funções
- O que faz: "Extração ordenada por coordenadas Y→X (resolve o problema de colunas misturadas)"
- Usa: 📄 PDF, 📂 Abre arquivos
- Bibliotecas: pdf.js
- Fala com: cdnjs.cloudflare.com
- Algumas funções: naturezaLabel, naturezaBadge, parseValorBR, fmtBR, extrairTextoPdf, extrairTextoOrdenado, parsearDtcCtc, UploadZone, SectionCard, InfoRow, PrevidenciarioPage, processarCnisOuCarta, processarDtcCtc, set, exportarCsv

### extrator de regras (2 versões)

**client/public/ferramentas/mini-juridico/ferramentas/extrator-regras.html** ⭐ mais completa — 20.0 KB, 207 linhas, 21 funções
- O que faz: "Extrator de Regras" — telas/seções: 🧩 Extrator de Regras · ' + (k + 1) + '. ' + E(i.titulo) + ' — botões: 📂 Escolher arquivos · ☑ Marcar todos · ⬇ Baixar o índice (.md) · 🤖 Resumir os marcados · ➕ Levar os marcados para o jurídico · 🤖 Resumir · ↩ Original · ➕ Levar
- Usa: 📝 Word, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Algumas funções: desligar, rol, desligar, rol, $, E, nota, tipoSugerido, deCodigo, deJSON, anda, deTexto, ehTitulo, deDocx, lerUm
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/cacabug/ferramentas/extrator-regras.js** — 19.2 KB, 3 linhas, 19 funções
- O que faz: "Extrator de Regras" — telas/seções: 🧩 Extrator de Regras · ' + (k + 1) + '. ' + E(i.titulo) + ' — botões: 📂 Escolher arquivos · ☑ Marcar todos · ⬇ Baixar o índice (.md) · 🤖 Resumir os marcados · ➕ Levar os marcados para o jurídico · 🤖 Resumir · ↩ Original · ➕ Levar
- Usa: 📝 Word, 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Algumas funções: desligar, rol, $, E, nota, tipoSugerido, deCodigo, deJSON, anda, deTexto, ehTitulo, deDocx, lerUm, processar, visiveis

### extrator de sites

**client/public/ferramentas/mini-juridico/ferramentas/extrator.html** — 22.3 KB, 267 linhas, 26 funções
- O que faz: "Extrator de Sites" — telas/seções: 🛠️ Extrator de Sites — botões: ⤓ Extrair · 📄 Código · 📝 Texto · 🔗 Links · 🧩 Arquivos da página · 📋 Copiar esta aba · ⤓ Baixar esta aba · 📦 Baixar tudo (.zip) · 👁 Ver
- Usa: 🗜 ZIP, 🌐 Pesquisa na internet, 💾 Salva no aparelho, 📲 Instalável (PWA)
- Fala com: site.com, api.allorigins.win, corsproxy.io, api.codetabs.com, api.cors.lol, r.jina.ai
- Algumas funções: desligar, rol, desligar, rol, $, esc, LEITOR, hist, salvarHist, renderHist, status, buscar, absoluto, analisar, addRec

### extrator html

**client/public/ferramentas/mini-juridico/js/lib/ferr/extrator_html.js** — 20.0 KB, 3 linhas, 22 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🗜 ZIP, 🌐 Pesquisa na internet, 💾 Salva no aparelho, 📲 Instalável (PWA)
- Fala com: site.com, api.allorigins.win, corsproxy.io, api.codetabs.com, api.cors.lol, r.jina.ai
- Algumas funções: $, esc, LEITOR, hist, salvarHist, renderHist, status, buscar, absoluto, analisar, addRec, extrair, realce, conteudoAba, mostrar

### extrator juridico html

**client/public/ferramentas/mini-juridico/js/lib/ferr/extrator-juridico_html.js** — 66.3 KB, 3 linhas, 63 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🤖 IA, ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho
- Bibliotecas: Vue, Tailwind, Bootstrap
- Fala com: site.com.br, www.calculojuridico.com.br, calculadorajuridica.com.br, previdenciario.com.br, www.jusbrasil.com.br, meu.inss.gov.br, www.stj.jus.br, portal.tcu.gov.br, www.trt3.jus.br, www.tjmg.jus.br, esaj.tjsp.jus.br, console.groq.com, aistudio.google.com, api.openai.com, openrouter.ai, api.groq.com, api.x.ai, api.mistral.ai, api.deepseek.com, api.anthropic.com, generativelanguage.googleapis.com, extrator-juridico.app, api.allorigins.win, corsproxy.io, api.codetabs.com
- Algumas funções: qs, qsa, esc, copyText, dlBlob, toast, loadKeyFromStorage, detectKeyProvider, detectProvider, saveKey, updateKeyHint, iaJuridico, usarJur, callAI, toggleAI

### extrator jurídico maikon caldeira oab mg

**client/public/ferramentas/mini-juridico/ferramentas/extrator-juridico.html** — 67.0 KB, 1071 linhas, 67 funções
- O que faz: "Extrator Jurídico — Maikon Caldeira OAB/MG 183712" — botões: 🔍 Extrair · Cálculo Jurídico · Calculadora Jurídica · Previdenciário.com · JusBrasil · INSS Digital · STJ · TCU · TRT-3 (MG) · TJMG
- Usa: 🤖 IA, ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho, 📲 Instalável (PWA)
- Bibliotecas: Vue, Tailwind, Bootstrap
- Fala com: site.com.br, www.calculojuridico.com.br, calculadorajuridica.com.br, previdenciario.com.br, www.jusbrasil.com.br, meu.inss.gov.br, www.stj.jus.br, portal.tcu.gov.br, www.trt3.jus.br, www.tjmg.jus.br, esaj.tjsp.jus.br, console.groq.com, aistudio.google.com, api.openai.com, openrouter.ai, api.groq.com, api.x.ai, api.mistral.ai, api.deepseek.com, api.anthropic.com, generativelanguage.googleapis.com, extrator-juridico.app, api.allorigins.win, corsproxy.io, api.codetabs.com
- Algumas funções: desligar, rol, desligar, rol, qs, qsa, esc, copyText, dlBlob, toast, loadKeyFromStorage, detectKeyProvider, detectProvider, saveKey, updateKeyHint

### extrator regras html

**client/public/ferramentas/mini-juridico/js/lib/ferr/extrator-regras_html.js** — 17.7 KB, 3 linhas, 17 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 📝 Word, 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: $, E, nota, tipoSugerido, deCodigo, deJSON, anda, deTexto, ehTitulo, deDocx, lerUm, processar, visiveis, pintar, pega

### f faxina pc

**client/public/ferramentas/mini-sk/js/97f-faxina-pc.js** — 25.3 KB, 209 linhas, 25 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP
- Algumas funções: E, PC, mb, chamar, diagnosticar, somaLixo, somaNM, somaDup, relatorio, mandarParaIA, build, pintar, corpo, telaOlhar, rodar

### f pasta viva

**client/public/ferramentas/mini-sk/js/86f-pasta-viva.js** — 9.5 KB, 145 linhas, 12 funções
- O que faz: "========================================================================="
- Algumas funções: nomeProj, pasta, assin, assinRec, estado, chamar, item, mandar, ir, iniciar, olhar, esvaziar

### f simular

**client/public/ferramentas/mini-sk/js/98f-simular.js** — 17.9 KB, 167 linhas, 15 funções
- O que faz: "========================================================================="
- Usa: 🎤 Ditado, 💾 Salva no aparelho, 📷 Câmera, 📲 Instalável (PWA)
- Algumas funções: desligar, rol, lista, ler, resolver, externo, examinar, add, consertar, montarPagina, dataURL, abrir, pintar, clique, mudou

### fatiar

**client/public/ferramentas/um-por-um/js/30-fatiar.js** — 533 B, 6 linhas, 1 funções
- O que faz: "30-fatiar */"
- Algumas funções: fatiar

### fatias de lb esc r nome

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/95-fatiador.js** — 50.5 KB, 598 linhas, 56 funções
- O que faz: "Fatias de ' + LB.esc(R.nome) + '"
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip
- Algumas funções: lineStates, nameOfJs, splitByStarts, pullComments, splitJs, tryBase, short, splitCss, splitPy, splitMd, splitPlain, splitHtml, push, langOf, slice
- 🚨 Tem marca da Replit (pode parar fora de lá).

### faxina

**client/public/ferramentas/mini-sk/js/lib/suas/faxina.js** — 432.2 KB, 3 linhas, 379 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 📝 Word, 🗜 ZIP, 🐙 GitHub, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, api.github.com
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).

### faxina de projetos

**client/public/ferramentas/laboratorio-sk/ferramentas/faxina-projetos.html** — 112.5 KB, 186 linhas, 112 funções
- O que faz: "Faxina de Projetos" — telas/seções: 🧹 Faxina de Projetos · 💬 Chats dentro do projeto · 🗑 Lixo · 📁 Pastas repetidas (iguais por dentro) · 🧬 Arquivos repetidos (mesmo conteúdo) — botões: 🧹 Limpar e baixar · 📤 Compartilhar
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: desligar, rol, desligar, rol, s, u, o, h, A, n, s, n, f, s, n
- 🚨 Tem marca da Replit (pode parar fora de lá).

### faxina de repetidos

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/faxina.html** — 126.7 KB, 473 linhas, 124 funções
- O que faz: "🧹 Faxina de Repetidos" — telas/seções: 🧹 Faxina de Repetidos · 1. Escolher · 2. O que achei · 3. Arrumar e baixar · Os mais repetidos (toque para ver onde estavam) — botões: 📂 Escolher arquivos ou zips · 🧹 Montar o zip arrumado · ⬇ Salvar · 📤 Enviar (Drive, Arquivos, WhatsApp…) · 📄 Só o mapa (.md) · 🧹 Começar de novo
- Usa: 📝 Word, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: desligar, rol, desligar, rol, s, u, o, h, A, n, s, n, f, s, n
- 🚨 Tem marca da Replit (pode parar fora de lá).

### faxina sk (2 versões)

**client/public/ferramentas/cacabug/ferramentas/faxina-sk.js** ⭐ mais completa — 431.7 KB, 3 linhas, 379 funções
- O que faz: "🧹 Faxina SK" — telas/seções: O que eu reconheci · Leitor Universal de Arquivos · Arraste seu arquivo aqui ou clique para selecionar · 📝 System Prompt · 💻 ${esc(tab.name || 'código_' + ti)} ${lang} — botões: 📱 Celular · ⌨️ Terminal · ♻️ Backup · 🧩 Projeto · 🎯 Ver e mudar · ☁️ Repositório · 🔐 Cofre · ⬇ Baixar tudo (.zip com as pastas) · 🤖 Mandar tudo para a IA (conversa) · ⬇
- Usa: 📝 Word, 🗜 ZIP, 🐙 GitHub, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, api.github.com
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/laboratorio-sk/ferramentas/faxina-sk.html** — 409.3 KB, 527 linhas, 366 funções
- O que faz: "🧹 Faxina SK" — telas/seções: O que eu reconheci · Leitor Universal de Arquivos · Arraste seu arquivo aqui ou clique para selecionar · 📝 System Prompt · 💻 ${esc(tab.name || 'código_' + ti)} ${lang} — botões: 📱 Celular · ⌨️ Terminal · ♻️ Backup · 🧩 Projeto · 🎯 Ver e mudar · ☁️ Repositório · 🔐 Cofre · ⬇ Baixar tudo (.zip com as pastas) · 🤖 Mandar tudo para a IA (conversa) · ⬇
- Usa: 📝 Word, 🗜 ZIP, 🐙 GitHub, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, api.github.com
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).

### fcm push notifications

**server/local-config.ts** — 7.2 KB, 176 linhas, 7 funções
- O que faz: "v1.4.0 — FCM Push Notifications"
- Usa: 🤖 IA, ⚖️ DJEN/CNJ/tribunal
- Fala com: api.anthropic.com, openrouter.ai, api.openai.com, api.groq.com, api.perplexity.ai, api.x.ai, api.together.xyz, api.mistral.ai, api.cohere.ai, generativelanguage.googleapis.com, api-publica.datajud.cnj.jus.br, www.googleapis.com, vision.googleapis.com
- Algumas funções: detectKeyProvider, readLocalConfig, writeLocalConfig, getLocalConfig, setLocalConfig, isConfigKey, applyLocalConfigToEnv

### ferramentas (3 versões)

**client/public/ferramentas/mini-juridico/js/70-ferramentas.js** ⭐ mais completa — 24.4 KB, 218 linhas, 20 funções
- O que faz: "========================================================================="
- Usa: 📝 Word, 🗜 ZIP, ⚖️ DJEN/CNJ/tribunal, 🧮 Cálculo judicial, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip
- Algumas funções: montar, meus, abre, tx, nuvem, paraHTML, idx, lerTexto, pintarMeus, abrirMeu, injetar, nota, paraTerminal, passarChave, tenta
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/cacabug/js/40-ferramentas.js** — 18.4 KB, 241 linhas, 29 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP
- Algumas funções: REG, baixar, tenta, campo, comKit, lista, porId, esperarHub, olha, criarFrame, noFrame, alimentar, abrir, abrirComparacao, guardarRelatorio

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/kits/receita-montar/js/40-ferramentas.js** — 7.4 KB, 136 linhas, 15 funções
- O que faz: "========================================================================="
- Algumas funções: REG, baixar, tenta, comKit, lista, porId, esperarHub, olha, criarFrame, noFrame, alimentar, abrir, abrirComparacao, guardarRelatorio, montarLista

### ferramentas montadas

**client/public/ferramentas/mini-sk/js/98c-montar.js** — 9.0 KB, 88 linhas, 9 funções
- O que faz: "Ferramentas montadas"
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: cdnjs.cloudflare.com, cdn.jsdelivr.net
- Algumas funções: fs, slug, noFimDoBody, achar, receitaAuto, lerReceita, hubHTML, semChiclete, fazer

### ferramentas páginas html que funcionam sozinhas abertas dentro do jurídi

**client/src/pages/ferramentas.tsx** — 13.8 KB, 117 linhas, 6 funções
- O que faz: "* 🧰 Ferramentas — páginas HTML que funcionam sozinhas, abertas DENTRO do jurídi"
- Usa: 📝 Word, 🧮 Cálculo judicial, 📂 Abre arquivos
- Algumas funções: base, Topo, FerramentasLista, entregar, nota, FerramentaAberta

### fica embaixo do campo chave própria mostra quem foi reconhecido ver mode

**client/src/components/chave-ajuda.tsx** — 4.4 KB, 50 linhas, 4 funções
- O que faz: "Fica embaixo do campo 🔑 Chave própria: mostra quem foi reconhecido, 🔄 Ver mode"
- Usa: 🤖 IA, 💾 Salva no aparelho
- Fala com: api.anthropic.com
- Algumas funções: ChaveAjuda, f, escolher, ver

### field

**client/src/components/ui/field.tsx** — 5.9 KB, 245 linhas, 10 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: FieldSet, FieldLegend, FieldGroup, Field, FieldContent, FieldLabel, FieldTitle, FieldDescription, FieldSeparator, FieldError

### filtros

**client/src/pages/robo-djen.tsx** — 49.2 KB, 1054 linhas, 5 funções
- O que faz: "── Filtros ───────────────────────────────────────────────────────────────"
- Usa: ⚖️ DJEN/CNJ/tribunal
- Fala com: comunicaapi.pje.jus.br
- Algumas funções: RoboDjenPage, gerarToken, copiarToken, buscarOAB, buscarProcesso

### form

**client/src/components/ui/form.tsx** — 4.1 KB, 177 linhas, 1 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: useFormField

### format theme name css selector

**client/src/components/ui/chart.tsx** — 10.5 KB, 368 linhas, 3 funções
- O que faz: "Format: { THEME_NAME: CSS_SELECTOR }"
- Usa: 🗺 Gráficos
- Algumas funções: useChart, ChartStyle, getPayloadConfigFromPayload

### fs

**client/public/ferramentas/mini-sk/js/10-fs.js** — 16.3 KB, 290 linhas, 16 funções
- O que faz: "========================================================================="
- Usa: 📝 Word, 💾 Salva no aparelho
- Algumas funções: extOf, baseName, dirName, norm, typeOf, decodeBytes, looksBinary, toBase64, fromBase64, recordFromBytes, saveNow, touch, getDir, sort, ensureParents

### g largura

**client/public/ferramentas/mini-sk/js/86g-largura.js** — 2.4 KB, 37 linhas, 4 funções
- O que faz: "========================================================================="
- Algumas funções: aplicar, ligar, mover, soltar

### g tudo

**client/public/ferramentas/mini-sk/js/98g-tudo.js** — 13.7 KB, 163 linhas, 18 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📲 Instalável (PWA)
- Algumas funções: fs, precisa, ehHtml, texto, atualizar, desligar, rol, noHead, destravarHtml, destravar, caminho, htmlAlvo, juntar, dividir, backup
- 🚨 Tem marca da Replit (pode parar fora de lá).

### g tudo de uma vez

**client/public/ferramentas/mini-sk/js/97g-tudo-de-uma-vez.js** — 22.4 KB, 275 linhas, 31 funções
- O que faz: "========================================================================="
- Algumas funções: fs, E, dirDe, base, slug, normalizar, juntar, externo, relativo, HTML, tirarTravas, separar, inline, ler, acharPaginasSoltas

### gasto

**client/public/ferramentas/mini-sk/js/81-gasto.js** — 9.6 KB, 142 linhas, 14 funções
- O que faz: "========================================================================="
- Algumas funções: dolar, limiteMes, avisoPedido, preco, brl, fmt, k, custo, registra, totais, antes, previa, resumoHTML, painel

### gerador de apk eas config (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/gerar-apk-eas.html** ⭐ mais completa — 19.2 KB, 372 linhas, 8 funções
- O que faz: "Gerador de APK — EAS Config" — telas/seções: Gerador de Config EAS · 1. Importar Projeto (ZIP) · 2. Configurar seu App · 3. Tipo de Build · ✅ Arquivos gerados! — botões: ⚡ Gerar Arquivos e Baixar ZIP
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip, Tailwind
- Fala com: cdn.tailwindcss.com, expo.dev
- Algumas funções: desligar, rol, loadZip, processZipFile, autoSlug, autoPackage, selectBuild, generateFiles
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/cacabug/ferramentas/gerar-apk-eas.js** — 18.6 KB, 3 linhas, 6 funções
- O que faz: "Gerador de APK — EAS Config" — telas/seções: Gerador de Config EAS · \n 1. Importar Projeto (ZIP)\n · \n 2. Configurar seu App\n · \n 3. Tipo de Build\n · ✅ Arquivos gerados! — botões: \n ⚡ Gerar Arquivos e Baixar ZIP\n
- Usa: 🗜 ZIP
- Bibliotecas: JSZip, Tailwind
- Fala com: cdn.tailwindcss.com, expo.dev
- Algumas funções: loadZip, processZipFile, autoSlug, autoPackage, selectBuild, generateFiles

### gerador de relatório extrator de arquivos

**client/public/ferramentas/cacabug/ferramentas/gerador-relatorio.js** — 24.2 KB, 3 linhas, 12 funções
- O que faz: "Gerador de Relatório + Extrator de Arquivos" — telas/seções: 📋 Gerador de Relatório + Extrator de Arquivos · Arquivo · ❌ Erro ao processar · 📊 Estatísticas Gerais · 📁 Arquivos — botões: Selecionar ZIP · ✕ · ⬇️ Baixar Arquivo · 📋 Copiar Código · Fechar · 📊 Exportar Relatório · 👁️ · ⬇️ · 🔍
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: handleFile, getFileType, displayReport, filterFiles, viewFile, analyzeFile, downloadFile, downloadCurrentFile, copyCurrentFile, closeModal, exportReport, escapeHtml
- 🚨 Tem marca da Replit (pode parar fora de lá).

### gerador eas build

**client/public/ferramentas/cacabug/ferramentas/gerador-eas.js** — 27.8 KB, 3 linhas, 13 funções
- O que faz: "📱 Gerador EAS Build" — telas/seções: 📱 Gerador de Configuração EAS Build · 👤 Dados da Conta · 📱 Configurações do App · 🔑 Token (onde colocar) · 🔄 GitHub Actions — botões: ⚡ Gerar automaticamente · ⚡ Gerar Todos os Arquivos → · 💾 Baixar ZIP com todos os arquivos · Ver configurações → · 📋 Copiar
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: switchTab, autoId, atualizar, importarProjeto, preencherDados, gerarTudo, renderArquivos, copiar, exportarZip, fileIcon, esc, escHtml, loadJSZ

### gerenciador chaves html

**client/public/ferramentas/mini-juridico/js/lib/ferr/gerenciador-chaves_html.js** — 16.4 KB, 3 linhas, 18 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🤖 IA, 💾 Salva no aparelho
- Fala com: corsproxy.io, generativelanguage.googleapis.com, api.groq.com, api.openai.com, openrouter.ai, openapi.monica.im, api.perplexity.ai
- Algumas funções: $, E, aviso, b64, de64, chaveDe, ler, gravar, abrir, inicio, esconder, nomeTipo, pintar, limpar, buscar

### gerenciador de chaves (2 versões)

**client/public/ferramentas/mini-juridico/ferramentas/gerenciador-chaves.html** ⭐ mais completa — 18.7 KB, 200 linhas, 22 funções
- O que faz: "Gerenciador de Chaves" — telas/seções: 🔑 Gerenciador de Chaves 27/11 · Minhas chaves · ' + E(i.nome) + ' — botões: 🔓 Abrir · 👁 · 💾 Guardar · Limpar · ⬇ JSON · ⬇ Markdown · ⬇ HTML · ⬆ Trazer de um arquivo · Salvar senha · 📋 Copiar
- Usa: 🤖 IA, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Fala com: corsproxy.io, generativelanguage.googleapis.com, api.groq.com, api.openai.com, openrouter.ai, openapi.monica.im, api.perplexity.ai
- Algumas funções: desligar, rol, desligar, rol, $, E, aviso, b64, de64, chaveDe, ler, gravar, abrir, inicio, esconder

**client/public/ferramentas/cacabug/ferramentas/chaves.js** — 17.6 KB, 3 linhas, 20 funções
- O que faz: "Gerenciador de Chaves" — telas/seções: 🔑 Gerenciador de Chaves 27/11 · Minhas chaves · ' + E(i.nome) + ' — botões: 🔓 Abrir · 👁 · 💾 Guardar · Limpar · ⬇ JSON · ⬇ Markdown · ⬇ HTML · ⬆ Trazer de um arquivo · Salvar senha · 📋 Copiar
- Usa: 🤖 IA, 💾 Salva no aparelho
- Fala com: corsproxy.io, generativelanguage.googleapis.com, api.groq.com, api.openai.com, openrouter.ai, openapi.monica.im, api.perplexity.ai
- Algumas funções: $, E, aviso, b64, de64, chaveDe, ler, gravar, abrir, inicio, esconder, nomeTipo, pintar, limpar, buscar

### github (2 versões)

**client/public/ferramentas/mini-sk/js/90-github.js** ⭐ mais completa — 26.5 KB, 369 linhas, 30 funções
- O que faz: "========================================================================="
- Usa: 🐙 GitHub
- Fala com: api.github.com, github.com
- Algumas funções: fs, gh, explain, pool, worker, gitSha, parseRepo, linkKey, getLink, setLink, marcarSinc, status, importRepo, push, comPaciencia
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/mini-juridico/js/52-github.js** — 8.8 KB, 113 linhas, 9 funções
- O que faz: "========================================================================="
- Usa: 🐙 GitHub
- Fala com: api.github.com, github.com
- Algumas funções: b64, gh, explicar, pedir, fim, repoPronto, guardarArquivo, enviar, puxar

### google drive sync sincronização completa de documentos

**server/routes/drive-sync.ts** — 11.8 KB, 274 linhas, 3 funções
- O que faz: "* Google Drive Sync — Sincronização completa de documentos"
- Usa: 📝 Word
- Fala com: www.googleapis.com, oauth2.googleapis.com
- Algumas funções: getDriveConfig, refreshAccessToken, driveRequest

### guarda o app para abrir sem internet páginas busca a nova primeiro atualiza s

**client/public/ferramentas/mini-juridico/sw.js** — 2.1 KB, 16 linhas, 0 funções
- O que faz: "Guarda o app para abrir sem internet. Páginas: busca a nova primeiro (atualiza s"
- Usa: 📝 Word, 🗜 ZIP, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- 🚨 Tem marca da Replit (pode parar fora de lá).

### guardar e puxar as receitas igual no ai studio no caça bug no mini sk e n (4 versões)

**client/public/ferramentas/ai-studio/js/receitas-guardar.js** ⭐ mais completa — 11.2 KB, 128 linhas, 21 funções
- O que faz: "💾 GUARDAR E PUXAR AS RECEITAS — igual no AI Studio, no Caça-Bug, no Mini SK e n"
- Usa: 🐙 GitHub, 💾 Salva no aparelho
- Fala com: api.github.com
- Algumas funções: cfg, salvarCfg, temToken, esc, enc, dec, limpo, juntar, gh, base, lerNuvem, mandarNuvem, auto, copiarTexto, copiarVelho

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/receitas-guardar.js** — 11.2 KB, 128 linhas, 21 funções
- O que faz: "💾 GUARDAR E PUXAR AS RECEITAS — igual no AI Studio, no Caça-Bug, no Mini SK e n"
- Usa: 🐙 GitHub, 💾 Salva no aparelho
- Fala com: api.github.com
- Algumas funções: cfg, salvarCfg, temToken, esc, enc, dec, limpo, juntar, gh, base, lerNuvem, mandarNuvem, auto, copiarTexto, copiarVelho

**client/public/ferramentas/mini-juridico/js/lib/receitas-guardar.js** — 11.2 KB, 128 linhas, 21 funções
- O que faz: "💾 GUARDAR E PUXAR AS RECEITAS — igual no AI Studio, no Caça-Bug, no Mini SK e n"
- Usa: 🐙 GitHub, 💾 Salva no aparelho
- Fala com: api.github.com
- Algumas funções: cfg, salvarCfg, temToken, esc, enc, dec, limpo, juntar, gh, base, lerNuvem, mandarNuvem, auto, copiarTexto, copiarVelho

**client/public/ferramentas/mini-sk/js/lib/receitas-guardar.js** — 11.2 KB, 128 linhas, 21 funções
- O que faz: "💾 GUARDAR E PUXAR AS RECEITAS — igual no AI Studio, no Caça-Bug, no Mini SK e n"
- Usa: 🐙 GitHub, 💾 Salva no aparelho
- Fala com: api.github.com
- Algumas funções: cfg, salvarCfg, temToken, esc, enc, dec, limpo, juntar, gh, base, lerNuvem, mandarNuvem, auto, copiarTexto, copiarVelho

### guardar no aparelho quando o servidor não responde apk versão build

**client/src/pages/playground.tsx** — 64.6 KB, 1505 linhas, 31 funções
- O que faz: "💾 Guardar NO APARELHO quando o servidor não responde (APK, versão "build","
- Usa: 📄 PDF, 🧮 Cálculo judicial, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: pdf.js, React, Firebase
- Fala com: virtserver.swaggerhub.com, cdnjs.cloudflare.com, unpkg.com
- Algumas funções: lerLocais, gravarLocais, ehLocal, App, mostrarStatus, handleFile, processarDados, get, copiarWord, salvarLocal, excluir, Field, testarAPI, detectMode, preprocessJSX

### guia das ferramentas do maikon o mesmo texto em todos os apps mini sk meu (2 versões)

**client/public/ferramentas/mini-sk/js/lib/guia-maikon.js** ⭐ mais completa — 16.7 KB, 119 linhas, 2 funções
- O que faz: "🧭 Guia das ferramentas do Maikon — o MESMO texto em todos os apps (Mini SK, Meu"
- Usa: 🧮 Cálculo judicial
- Algumas funções: resumoParaClaude, esconder
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/meu-chat/js/lib/guia-maikon.js** — 16.2 KB, 118 linhas, 2 funções
- O que faz: "🧭 Guia das ferramentas do Maikon — o MESMO texto em todos os apps (Mini SK, Meu"
- Usa: 🧮 Cálculo judicial
- Algumas funções: resumoParaClaude, esconder
- 🚨 Tem marca da Replit (pode parar fora de lá).

### guia das versões o que é cada app do maikon qual a versão atual e como us

**client/public/ferramentas/meu-chat/js/lib/guia-versoes.js** — 14.7 KB, 179 linhas, 1 funções
- O que faz: "🧭 Guia das VERSÕES — o que é cada app do Maikon, qual a versão atual, e COMO US"
- Usa: 🧮 Cálculo judicial, ☁️ Banco online
- Algumas funções: texto
- 🚨 Tem marca da Replit (pode parar fora de lá).

### h node extra

**client/public/ferramentas/mini-sk/js/86h-node-extra.js** — 5.0 KB, 68 linhas, 4 funções
- O que faz: "========================================================================="
- Algumas funções: st, puxar, ligarArvore, montar

### h suas

**client/public/ferramentas/mini-sk/js/98h-suas.js** — 9.0 KB, 110 linhas, 7 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP
- Algumas funções: LISTA, carregar, baixar, tenta, mandarProjeto, nota, abrir

### h tela e duvidas

**client/public/ferramentas/mini-sk/js/97h-tela-e-duvidas.js** — 8.5 KB, 114 linhas, 13 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Algumas funções: fs, E, desligar, rol, HTML, CSS, analisar, soltar, firmar, foto, aplicar, pintar, build

### health

**server/routes/health.ts** — 277 B, 11 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### helpers

**server/routes/upload.ts** — 25.4 KB, 587 linhas, 6 funções
- O que faz: "── Helpers ───────────────────────────────────────────────────────────────────"
- Usa: 🤖 IA, 📄 PDF, 📝 Word, 🔎 OCR
- Bibliotecas: pdf.js, Tesseract, mammoth
- Fala com: vision.googleapis.com, api.openai.com
- Algumas funções: cleanHtml, extractRtf, extractOdt, extractEpub, ocrImageWithVision, extractTextFromPDF

### highlight

**client/public/ferramentas/mini-sk/js/30-highlight.js** — 6.5 KB, 127 linhas, 4 funções
- O que faz: "========================================================================="
- Bibliotecas: highlight.js
- Algumas funções: esc, span, lex, html

### historico

**client/src/pages/historico.tsx** — 6.0 KB, 137 linhas, 2 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: Historico, formatDate

### hover card

**client/src/components/ui/hover-card.tsx** — 1.2 KB, 28 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### i exec html return m m replace s g trim const slug s s app normalize nfd replace g tolowercase replace a z0 g replace g slice app const initials s const all string s replace a z0 i split s filter boolean const w all filter x de da do das dos e a o the of i test x length all filter x de da do das dos e a o the of i test x all return w w w w slice touppercase function colorof s let h for const ch of string s h h ch charcodeat return hsl h tornar instalável index html usa manifest json outra página da mesma pasta ganha o próprio ex hub webmanifest const manifestof page index html i test fs basename page manifest json fs basename page replace html i webmanifest function swtext name files return service worker js gerado pelo mini sk em new date tolocalestring pt br n não precisa mexer ele guarda sozinho o que o app usa n const prefixo sk slug name n const cache prefixo date now tostring n lista feita automaticamente para funcionar sem internet logo após instalar n const guardar json stringify files null replace g n replace n replace n n n self addeventlistener install e n self skipwaiting n e waituntil caches open cache then c promise all guardar map u c add u catch null n n n self addeventlistener activate e n e waituntil caches keys n then ks promise all ks filter k k startswith prefixo k cache map k caches delete k n then self clients claim n n n primeiro a internet sempre a versão nova sem internet a cópia guardada n self addeventlistener fetch e n const req e request n if req method get new url req url origin location origin return n e respondwith n fetch req then res n if res ok const copia res clone caches open cache then c c put req copia n igual ao workbox da replit página que não existe rota do app abre o index n if res status req mode navigate return caches match then r r fetch n return res n catch caches match req ignoresearch true then r r req mode navigate caches match undefined n n n function patchhead html block html html replace t s g html html replace t s n gi html html replace t brel manifest apple touch icon icon shortcut icon mask icon s n gi html html replace t bname theme color mobile web app capable apple mobile web app w s n gi html html replace t s s s n gi m body serviceworker test body register test body body length i test html return html replace i block if i test html return html replace i m m n block return block html builds vite react da replit usam assets só funciona na raiz do domínio netlify em pasta do github pages ou aberto da pasta a tela fica branca troca por caminho relativo function fixabsolutepaths page const report const dir fs dirname page const relp fromdir target const r rel fromdir target return r startswith r r const fixref fromdir p const clean p split const t fs norm clean if t fs exists t fs isfolder t return null return relp fromdir t p slice clean length let n let html fs read page const html2 html replace s src href content data src gi m a p z const r fixref dir p if r n return a r z return m if n fs write page html2 silent true report push troquei n caminho s por em page era isso que deixava a tela branca fora do netlify let c for const f of fs list filter x css i test x const t fs read f if t null continue const fd fs dirname f const t2 t replace url s s g m q p const r fixref fd p if r c return url q r q return m if t2 t fs write f t2 silent true if c report push troquei c caminho s nos arquivos css const isspa id root app i test html2 type module i test html2 if isspa const pre dir dir const js fs list filter x x startswith pre js i test x some x assets test fs read x if js report push o javascript do build ainda tem assets dentro se alguma parte não carregar no github pages o certo é refazer o build com base no vite config base me traga o projeto que eu ajusto if browserrouter createbrowserrouter history pushstate test fs list filter x x startswith pre js i test x map x fs read x join n slice 4e6 report push ℹ o app usa rotas páginas tipo login criei o html igual ao index para o github pages abrir essas páginas if fs exists pre html fs read pre html includes pwa inicio fs write pre html fs read page silent true if report some r r includes html report push criei o html cópia do index no github pages evita página não encontrada ao recarregar return report async function makeinstallable page o const report fixabsolutepaths page const dir fs dirname page const pre dir dir let html fs read page ícones const hasicons fs exists pre icons icon png fs exists pre icons icon png fs exists pre icons maskable png if hasicons o newicons if imgel cfg texto def texto cfg texto initials o name savefiles await iconfiles dir sizes png report push hasicons ícones refeitos criei os ícones sizes length tamanhos maskable svg favicon em pre icons else report push ícones já existiam mantive manifest const icons sizes filter s s fs exists pre icons icon s png map s src icons icon s png sizes s x s type image png purpose any icons push src icons maskable png sizes 192x192 type image png purpose maskable src icons maskable png sizes 512x512 type image png purpose maskable src icons icon svg sizes any type image svg xml purpose any let old const manname manifestof page try old json parse fs read pre manname catch const start fs basename page tolowercase index html fs basename page const man object assign old name o name short name o short o name slice description o desc old description o name id app slug o name start slug fs basename page replace html i start url start scope display o display orientation o orientation background color o bg theme color o theme lang pt br dir ltr icons if o shortcuts o shortcuts length man shortcuts o shortcuts fs write pre manname json stringify man null n silent true report push old name atualizei criei o pre manname icons length ícones o display o orientation service worker com lista automática const list concat fs list filter f dir f startswith pre sk git zip apk aab exe map i test f slice pre length fs get f size f slice pre length const files o offline list slice fs basename page manname fs write pre service worker js swtext o name files silent true report push service worker o offline com files length arquivos listados sozinho funciona sem internet leve guarda o que for usado const viewport name viewport i test html n const charset charset i test html n const title titleof html sk esc o name

**client/public/ferramentas/mini-sk/js/95-pwa.js** — 50.8 KB, 613 linhas, 58 funções
- O que faz: "]*>([^ /i.exec(html || ''); return m ? m[1].replace(/\s+/g, ' ').trim() : ''; }; const slug = (s) => (s || 'app').normalize('NFD').replace(/[̀-ͯ]/g, '').toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '').slice(0, 30) || 'app'; const initials = (s) => { const all = String(s || '?').replace(/\.[a-z0-9]+$/i, '').split(/[\s_\-.]+/).filter(Boolean); const w = all.filter((x) => !/^(de|da|do|das|dos|e|a|o|the|of)$/i.test(x)).length ? all.filter((x) => !/^(de|da|do|das|dos|e|a|o|the|of)$/i.test(x)) : all; return ((w[0] || '?')[0] + (w[1] ? w[1][0] : (w[0] || '').slice(1, 2))).toUpperCase(); }; function colorOf(s) { let h = 0; for (const ch of String(s)) h = (h * 31 + ch.charCodeAt(0)) >>> 0; return 'hsl(' + (h % 360) + ' 62% 48%)'; } // ── Tornar instalável ─────────────────────────────────────────────────────── /** index.html usa manifest.json; outra página da mesma pasta ganha o próprio (ex.: hub.webmanifest). */ const manifestOf = (page) => /^index\.html?$/i.test(fs().baseName(page)) ? 'manifest.json' : fs().baseName(page).replace(/\.html?$/i, '') + '.webmanifest'; function swText(name, files) { return '// service-worker.js — gerado pelo Mini SK em ' + new Date().toLocaleString('pt-BR') + '\n' + '// Não precisa mexer: ele guarda sozinho o que o app usa.\n' + "const PREFIXO = 'sk-" + slug(name) + "-';\n" + "const CACHE = PREFIXO + '" + Date.now().toString(36) + "';\n" + '// Lista feita automaticamente (para funcionar sem internet logo após instalar)\n' + 'const GUARDAR = ' + JSON.stringify(files, null, 0).replace(/","/g, '",\n "').replace(/^\[/, '[\n ').replace(/\]$/, '\n]') + ';\n\n' + "self.addEventListener('install', (e) => {\n self.skipWaiting();\n e.waitUntil(caches.open(CACHE).then((c) => Promise.all(GUARDAR.map((u) => c.add(u).catch(() => null)))));\n});\n\n" + "self.addEventListener('activate', (e) => {\n e.waitUntil(caches.keys()\n .then((ks) => Promise.all(ks.filter((k) => k.startsWith(PREFIXO) && k !== CACHE).map((k) => caches.delete(k))))\n .then(() => self.clients.claim()));\n});\n\n" + '// Primeiro a internet (sempre a versão nova); sem internet, a cópia guardada.\n' + "self.addEventListener('fetch', (e) => {\n const req = e.request;\n if (req.method !== 'GET' || new URL(req.url).origin !== location.origin) return;\n e.respondWith(\n fetch(req).then((res) => {\n if (res.ok) { const copia = res.clone(); caches.open(CACHE).then((c) => c.put(req, copia)); }\n // Igual ao Workbox da Replit: página que não existe (rota do app) abre o index\n if (res.status === 404 && req.mode === 'navigate') return caches.match('./').then((r) => r || fetch('./'));\n return res;\n }).catch(() => caches.match(req, { ignoreSearch: true }).then((r) => r || (req.mode === 'navigate' ? caches.match('./') : undefined)))\n );\n});\n"; } function patchHead(html, block) { html = html.replace(/[ \t]* \s*/g, ''); html = html.replace(/[ \t]* ]*-->\s*\n?/gi, ''); html = html.replace(/[ \t]* ]*\brel=["']?(?:manifest|apple-touch-icon|icon|shortcut icon|mask-icon)["']?[^>]*>\s*\n?/gi, ''); html = html.replace(/[ \t]* ]*\bname=["']?(?:theme-color|mobile-web-app-capable|apple-mobile-web-app-[\w-]+)["']?[^>]*>\s*\n?/gi, ''); html = html.replace(/[ \t]* ]*>([\s\S]*?) \s*\n?/gi, (m, body) => (/serviceWorker/.test(body) && /register/.test(body) && body.length /i.test(html)) return html.replace(/ /i, block + ' '); if (/ ]*>/i.test(html)) return html.replace(/ ]*>/i, (m) => m + '\n' + block); return block + html; } /** Builds (Vite/React da Replit) usam "/assets/..." — só funciona na raiz do domínio (Netlify). Em pasta do GitHub Pages ou aberto da pasta, a tela fica branca. Troca por caminho relativo. */ function fixAbsolutePaths(page) { const report = []; const dir = fs().dirName(page); const relp = (fromDir, target) => { const r = rel(fromDir, target); return r.startsWith('../') ? r : './' + r; }; const fixRef = (fromDir, p) => { const clean = p.split(/[?#]/)[0]; const t = fs().norm(clean); if (!t || !(fs().exists(t) || fs().isFolder(t))) return null; return relp(fromDir, t) + p.slice(clean.length); }; let n = 0; let html = fs().read(page) || ''; const html2 = html.replace(/(\s(?:src|href|content|data-src)=["'])\/(?!\/)([^"']+)(["'])/gi, (m, a, p, z) => { const r = fixRef(dir, p); if (r) { n++; return a + r + z; } return m; }); if (n) { fs().write(page, html2, { silent: true }); report.push('🔧 Troquei ' + n + ' caminho(s) "/..." por "./..." em ' + page + ' (era isso que deixava a tela branca fora do Netlify)'); } let c = 0; for (const f of fs().list().filter((x) => /\.css$/i.test(x))) { const t = fs().read(f); if (t == null) continue; const fd = fs().dirName(f); const t2 = t.replace(/url\(\s*(['"]?)\/(?!\/)([^'")]+)\1\s*\)/g, (m, q, p) => { const r = fixRef(fd, p); if (r) { c++; return 'url(' + q + r + q + ')'; } return m; }); if (t2 !== t) fs().write(f, t2, { silent: true }); } if (c) report.push('🔧 Troquei ' + c + ' caminho(s) "/..." nos arquivos CSS'); const isSpa = / ]+id=["'](?:root|app)["']/i.test(html2) && /type=["']module["']/i.test(html2); if (isSpa) { const pre = dir ? dir + '/' : ''; const js = fs().list().filter((x) => x.startsWith(pre) && /\.js$/i.test(x)).some((x) => /["'`]\/assets\//.test(fs().read(x) || '')); if (js) report.push('⚠️ O JavaScript do build ainda tem "/assets/" dentro. Se alguma parte não carregar no GitHub Pages, o certo é refazer o build com base "./" (no vite.config: base: \'./\'). Me traga o projeto que eu ajusto.'); if (/BrowserRouter|createBrowserRouter|history\.pushState/.test(fs().list().filter((x) => x.startsWith(pre) && /\.js$/i.test(x)).map((x) => fs().read(x) || '').join('\n').slice(0, 4e6))) report.push('ℹ️ O app usa rotas (páginas tipo /login). Criei o 404.html igual ao index para o GitHub Pages abrir essas páginas.'); if (!fs().exists(pre + '404.html') || (fs().read(pre + '404.html') || '').includes('PWA:inicio')) { fs().write(pre + '404.html', fs().read(page), { silent: true }); if (!report.some((r) => r.includes('404.html'))) report.push('✅ Criei o 404.html (cópia do index) — no GitHub Pages, evita "página não encontrada" ao recarregar'); } } return report; } async function makeInstallable(page, o) { const report = fixAbsolutePaths(page); const dir = fs().dirName(page); const pre = dir ? dir + '/' : ''; let html = fs().read(page) || ''; // 1. ícones const hasIcons = fs().exists(pre + 'icons/icon-192.png') && fs().exists(pre + 'icons/icon-512.png') && fs().exists(pre + 'icons/maskable-512.png'); if (!hasIcons || o.newIcons) { if (!imgEl && cfg.texto === DEF.texto) cfg.texto = initials(o.name); saveFiles(await iconFiles(dir, SIZES, 'png')); report.push((hasIcons ? '♻️ Ícones refeitos' : '✅ Criei os ícones') + ' (' + SIZES.length + ' tamanhos + maskable + SVG + favicon) em ' + (pre || '') + 'icons/'); } else report.push('👍 Ícones já existiam — mantive'); // 2. manifest const icons = SIZES.filter((s) => s >= 48 && fs().exists(pre + 'icons/icon-' + s + '.png')).map((s) => ({ src: 'icons/icon-' + s + '.png', sizes: s + 'x' + s, type: 'image/png', purpose: 'any' })); icons.push({ src: 'icons/maskable-192.png', sizes: '192x192', type: 'image/png', purpose: 'maskable' }, { src: 'icons/maskable-512.png', sizes: '512x512', type: 'image/png', purpose: 'maskable' }, { src: 'icons/icon.svg', sizes: 'any', type: 'image/svg+xml', purpose: 'any' }); let old = {}; const manName = manifestOf(page); try { old = JSON.parse(fs().read(pre + manName) || '{}'); } catch {} const start = fs().baseName(page).toLowerCase() === 'index.html' ? './' : './' + fs().baseName(page); const man = Object.assign({}, old, { name: o.name, short_name: o.short || o.name.slice(0, 12), description: o.desc || old.description || o.name, id: './app-' + slug(o.name) + (start === './' ? '' : '-' + slug(fs().baseName(page).replace(/\.html?$/i, ''))), start_url: start, scope: './', display: o.display, orientation: o.orientation, background_color: o.bg, theme_color: o.theme, lang: 'pt-BR', dir: 'ltr', icons, }); if (o.shortcuts && o.shortcuts.length) man.shortcuts = o.shortcuts; fs().write(pre + manName, JSON.stringify(man, null, 2) + '\n', { silent: true }); report.push((old.name ? '♻️ Atualizei' : '✅ Criei') + ' o ' + pre + manName + ' (' + icons.length + ' ícones, ' + o.display + ', ' + o.orientation + ')'); // 3. service worker com lista automática const list = ['./'].concat(fs().list().filter((f) => (!dir || f.startsWith(pre)) && !/^\.sk\/|(^|\/)\.git|\.(zip|apk|aab|exe|map)$/i.test(f.slice(pre.length)) && (fs().get(f).size || 0) './' + f.slice(pre.length))); const files = o.offline ? list.slice(0, 3000) : ['./', './' + fs().baseName(page), './' + manName]; fs().write(pre + 'service-worker.js', swText(o.name, files), { silent: true }); report.push('✅ Service worker ' + (o.offline ? 'com ' + files.length + ' arquivos listados SOZINHO (funciona sem internet)' : 'leve (guarda o que for usado)')); // 4. const viewport = / ]+name=["']?viewport/i.test(html) ? '' : ' \n'; const charset = / ]+charset/i.test(html) ? '' : ' \n'; const title = titleOf(html) ? '' : ' ' + SK.esc(o.name) + '"
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Fala com: mail.google.com, www.google.com
- Algumas funções: fs, gradFill, shapePath, hexA, content, draw, render, toBytes, svg, ico, iconFiles, saveFiles, rel, resolveFrom, titleOf
- 🚨 Tem marca da Replit (pode parar fora de lá).

### i node rodar

**client/public/ferramentas/mini-sk/js/86i-node-rodar.js** — 9.3 KB, 132 linhas, 12 funções
- O que faz: "========================================================================="
- Fala com: registry.npmjs.org, www.npmjs.com
- Algumas funções: pacote, comando, rodarTudo, procurar, porNoPackage, atualizar, secao, $, msg, rodar, buscar, instalar

### i oficina

**client/public/ferramentas/mini-sk/js/98i-oficina.js** — 33.4 KB, 280 linhas, 36 funções
- O que faz: "========================================================================="
- Usa: 📝 Word, 🗜 ZIP, 📂 Abre arquivos
- Fala com: cdn.jsdelivr.net
- Algumas funções: abrir, fechar, card, precisaProjeto, telaProcesso, st, organizar, pintarRes, escolhidos, aplicar, md, terminalLigado, lerMinhas, gravarMinhas, kDe
- 🚨 Tem marca da Replit (pode parar fora de lá).

### i resultado

**client/public/ferramentas/mini-sk/js/97i-resultado.js** — 3.9 KB, 54 linhas, 3 funções
- O que faz: "========================================================================="
- Algumas funções: E, porNoProjeto, paraDuvidas

### ia (2 versões)

**client/public/ferramentas/cacabug/js/70-ia.js** ⭐ mais completa — 11.3 KB, 132 linhas, 15 funções
- O que faz: "========================================================================="
- Usa: 📝 Word, 📂 Abre arquivos
- Algumas funções: quadro, mandar, esconderChaves, colar, precisaProjeto, CHAT_URL, carregarQuadro, por, trocarChat, acao, escolher, pintar, ajustarAltura, entregarAoChat, montar

**client/public/ferramentas/mini-juridico/js/10-ia.js** — 21.5 KB, 278 linhas, 18 funções
- O que faz: "========================================================================="
- Usa: 🤖 IA
- Fala com: generativelanguage.googleapis.com, api.groq.com, openrouter.ai, api.openai.com, openapi.monica.im, api.perplexity.ai, assistente-juridico.local, corsproxy.io, api.anthropic.com
- Algumas funções: cfg, salvar, sistemaBase, textoDeErro, gFetch, corpoGemini, gemini, groq, ollamaPedir, ollama, ollamaInfo, compat, claude, modelosOpenRouter, temChaveDe

### iara mapeador profissional de dependências (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/iara-mapeador.html** ⭐ mais completa — 31.6 KB, 867 linhas, 34 funções
- O que faz: "Iara 2.0 - Mapeador Profissional de Dependências" — telas/seções: 🕸️ Iara 2.0 — Mapeador Profissional · 📂 Nenhum arquivo carregado · 📄 Arquivo · 📥 Importa (${file.imports.length}) · 📤 Importado por (${file.importedBy.length}) — botões: 🔄 Reorganizar · 📋 Painel · 📊 Relatório · 💾 Baixar · 📈 Estatísticas · 🗑️ Limpar
- Usa: 📄 PDF, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: jsPDF, pdf.js, JSZip
- Fala com: cdnjs.cloudflare.com
- Algumas funções: desligar, rol, resizeCanvas, loadFiles, loadZip, loadTarGz, loadTar, isCodeFile, addFile, finishLoading, parseImports, resolveImportedBy, resolveImport, detectCycles, dfs
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/cacabug/ferramentas/iara-mapeador.js** — 31.4 KB, 3 linhas, 32 funções
- O que faz: "Iara 2.0 - Mapeador Profissional de Dependências" — telas/seções: 🕸️ Iara 2.0 — Mapeador Profissional · 📂 Nenhum arquivo carregado · 📄 Arquivo · 📥 Importa (${file.imports.length}) · 📤 Importado por (${file.importedBy.length}) — botões: 🔄 Reorganizar · 📋 Painel · 📊 Relatório · 💾 Baixar · 📈 Estatísticas · 🗑️ Limpar
- Usa: 📄 PDF, 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: jsPDF, pdf.js, JSZip
- Fala com: cdnjs.cloudflare.com
- Algumas funções: resizeCanvas, loadFiles, loadZip, loadTarGz, loadTar, isCodeFile, addFile, finishLoading, parseImports, resolveImportedBy, resolveImport, detectCycles, dfs, buildNodes, layoutGraph

### iara suite code editor apk builder site extractor

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/iara-suite.html** — 79.5 KB, 1539 linhas, 98 funções
- O que faz: "Iara Suite — Code Editor · APK Builder · Site Extractor" — telas/seções: 🔑 Chaves de API · 📦 APK Builder · Iara Suite · 🔍 Extrator de Sites Jurídicos · Olá, Mundo! — botões: 💻 Code Editor · 📦 APK Builder · 🔍 Site Extractor · + Novo · 💾 Salvar · 📥 Baixar ZIP · 📤 Importar ZIP · 🤖 IA · 🔑 Chaves · 🗑 Limpar
- Usa: 🤖 IA, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip, Vue, Tailwind, Bootstrap
- Fala com: www.calculojuridico.com.br, previdenciario.com.br, calculadorajuridica.com.br, www.jusbrasil.com.br, meu.inss.gov.br, api.openai.com, api.anthropic.com, openrouter.ai, api.groq.com, api.x.ai, api.mistral.ai, generativelanguage.googleapis.com, iara-suite.app, nodejs.org, schemas.android.com, api.allorigins.win, corsproxy.io, api.codetabs.com
- Algumas funções: desligar, rol, desligar, rol, qs, qsa, ls, lsSet, switchTab, detectProvider, getActiveSlot, updateAIStatus, openKeyModal, closeKeyModal, renderSlots
- 📎 Depende de arquivos .js separados (precisa deles junto).

### importar

**client/public/ferramentas/mini-juridico/js/15-importar.js** — 3.5 KB, 60 linhas, 6 funções
- O que faz: "========================================================================="
- Usa: 📄 PDF, 📝 Word
- Bibliotecas: pdf.js, mammoth
- Fala com: cdnjs.cloudflare.com
- Algumas funções: pdf, docx, rtf, htmlParaTexto, lerArquivo, escolher

### index (2 versões)

**server/routes/index.ts** ⭐ mais completa — 1.4 KB, 41 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

**server/index.ts** — 518 B, 20 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### índice do zip ai studio (2 versões)

**client/public/ferramentas/ai-studio/js/zip-indice.js** ⭐ mais completa — 5.2 KB, 50 linhas, 5 funções
- O que faz: "📑 Índice do zip — AI Studio (04/12)"
- Algumas funções: tok, visiveis, total, pintar, fim

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/zip-indice.js** — 5.2 KB, 50 linhas, 5 funções
- O que faz: "📑 Índice do zip — AI Studio (04/12)"
- Algumas funções: tok, visiveis, total, pintar, fim

### input

**client/src/components/ui/input.tsx** — 768 B, 23 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### input otp

**client/src/components/ui/input-otp.tsx** — 2.1 KB, 70 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### integrações com sistemas jurídicos externos

**server/routes/integracoes.ts** — 19.7 KB, 504 linhas, 1 funções
- O que faz: "* Integrações com sistemas jurídicos externos:"
- Usa: ⚖️ DJEN/CNJ/tribunal
- Fala com: esaj.tjsp.jus.br, projudi.tjgo.jus.br, seeu.mj.gov.br, eproc.trf4.jus.br, processo.stj.jus.br, esaj.tjba.jus.br, esaj.tjsc.jus.br, esaj.tjce.jus.br, projudi.tjpr.jus.br, projudi.tjam.jus.br, eproc.trf5.jus.br, gateway.cloud.pje.jus.br, datajud.cnj.jus.br, jurisprudencia.stf.jus.br, scon.stj.jus.br, jurisprudencia.tst.jus.br
- Algumas funções: ex

### interceptor global de fetch redireciona api para servidor configurado

**client/src/main.tsx** — 1.5 KB, 31 linhas, 0 funções
- O que faz: "── Interceptor global de fetch — redireciona /api/... para servidor configurado"
- Usa: 💾 Salva no aparelho

### internet

**client/public/ferramentas/mini-juridico/js/16-internet.js** — 3.8 KB, 51 linhas, 4 funções
- O que faz: "========================================================================="
- Usa: 🌐 Pesquisa na internet
- Fala com: serper.dev, app.tavily.com, api-dashboard.search.brave.com, google.serper.dev, api.tavily.com, api.search.brave.com, r.jina.ai
- Algumas funções: cfg, buscar, lerLink, preparar

### internet para a ia do mini sk pesquisar duckduckgo grátis sem chave e le

**client/public/ferramentas/mini-sk/js/80b-web.js** — 9.7 KB, 159 linhas, 12 funções
- O que faz: "🌐 Internet para a IA do Mini SK: pesquisar (DuckDuckGo, grátis, sem chave) e le"
- Usa: 🌐 Pesquisa na internet
- Fala com: r.jina.ai, api.allorigins.win, duckduckgo.com, pt.wikipedia.org, html.duckduckgo.com, lite.duckduckgo.com
- Algumas funções: porAndroid, comTempo, texto, limpar, linkReal, lerResultadosHTML, lerResultadosMD, wikipedia, pesquisar, lerPagina, blocoPesquisa, blocoLink

### inventario

**client/public/ferramentas/mini-sk/js/88-inventario.js** — 15.2 KB, 183 linhas, 15 funções
- O que faz: "========================================================================="
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 📄 PDF, 📝 Word, 🗜 ZIP, 🔎 OCR, ⚖️ DJEN/CNJ/tribunal, 🧮 Cálculo judicial, 🌐 Pesquisa na internet, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📷 Câmera, 📲 Instalável (PWA), 🗺 Gráficos
- Bibliotecas: jsPDF, pdf.js, JSZip, Tesseract, mammoth, Chart.js, Tailwind, Bootstrap, highlight.js, Monaco, CodeMirror, Supabase, Firebase
- Algumas funções: fs, texto, limpaTag, familia, analisar, lerArquivos, doProjeto, completude, grupos, oQueFaz, render, manualMD, pedirIA, build, $
- 🚨 Tem marca da Replit (pode parar fora de lá).

### item

**client/src/components/ui/item.tsx** — 4.4 KB, 194 linhas, 10 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: ItemGroup, ItemSeparator, Item, ItemMedia, ItemContent, ItemTitle, ItemDescription, ItemActions, ItemHeader, ItemFooter

### j banco playground

**client/public/ferramentas/mini-sk/js/98j-banco-playground.js** — 9.0 KB, 82 linhas, 9 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Algumas funções: painel, pintar, porNoProjeto, salvar, pintar, apagar, trancar, destrancar, abrirExemplo

### j esc atual titulo

**client/public/ferramentas/mini-juridico/js/30-editor.js** — 13.1 KB, 133 linhas, 13 funções
- O que faz: "' + J.esc(atual.titulo) + '"
- Usa: 📄 PDF, 📝 Word
- Algumas funções: $, montar, voltarSelecao, estilizar, marcarMudou, html, texto, nomeArquivo, paginaHtml, abrir, salvar, iaNaSelecao, pedido

### janela do pc igual ao mini sk para pc um botão para a janela ir de (3 versões)

**client/public/ferramentas/cacabug/js/janela-pc.js** ⭐ mais completa — 1.7 KB, 20 linhas, 3 funções
- O que faz: "🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de"
- Usa: 💾 Salva no aparelho
- Algumas funções: ler, por, botao

**client/public/ferramentas/meu-chat/js/janela-pc.js** — 1.7 KB, 20 linhas, 3 funções
- O que faz: "🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de"
- Usa: 💾 Salva no aparelho
- Algumas funções: ler, por, botao

**client/public/ferramentas/mini-juridico/js/janela-pc.js** — 1.7 KB, 20 linhas, 3 funções
- O que faz: "🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de"
- Usa: 💾 Salva no aparelho
- Algumas funções: ler, por, botao

### js 05a markdown js

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/05a-markdown.js** — 2.5 KB, 70 linhas, 0 funções
- O que faz: "js/05a-markdown.js */"

### js 06b scripts fim js

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/06b-scripts-fim.js** — 6.5 KB, 188 linhas, 9 funções
- O que faz: "js/06b-scripts-fim.js */"
- Algumas funções: patchScriptGen, highlightScript, copyScript, downloadBAT, downloadSH, downloadPS1, downloadMakefile, downloadAll, _dl

### js 07a busca npm js

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/07a-busca-npm.js** — 6.0 KB, 168 linhas, 6 funções
- O que faz: "js/07a-busca-npm.js */"
- Fala com: registry.npmjs.org, www.npmjs.com
- Algumas funções: NpmSearch, search, renderResults, translateDesc, install, setupLiveSearch

### js 15a tar js

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/15a-tar.js** — 2.4 KB, 45 linhas, 5 funções
- O que faz: "js/15a-tar.js */"
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: ehTar, descompactar, texto, octal, abrir
- 🚨 Tem marca da Replit (pode parar fora de lá).

### js analisar js

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/04-analisar.js** — 29.0 KB, 816 linhas, 29 funções
- O que faz: "js/04-analisar.js */"
- Usa: ☁️ Banco online
- Algumas funções: CodeAnalyzer, analyze, detectFrameworks, detectBugs, detectConsoleLogs, detectRoutes, buildStructureMap, renderSummary, setText, renderFrameworks, renderBugs, labelBugType, setBugFilter, renderConsoleLogs, renderRoutes

### js casca js

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/00-casca.js** — 11.0 KB, 328 linhas, 21 funções
- O que faz: "js/00-casca.js */"
- Usa: 💾 Salva no aparelho
- Algumas funções: Shell, triggerAutoSave, restoreSession, navigate, openTab, activateTab, closeTab, renderTabs, toast, openModal, closeModal, updateStatusBar, updateBadges, b, updateSidebarInfo

### js celular js

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/10-celular.js** — 1.2 KB, 20 linhas, 2 funções
- O que faz: "js/10-celular.js */"
- Algumas funções: celular, alternar

### js dependencias js

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/03-dependencias.js** — 28.6 KB, 733 linhas, 34 funções
- O que faz: "js/03-dependencias.js */"
- Usa: 🗺 Gráficos
- Bibliotecas: Chart.js, React, Vue, Tailwind, Bootstrap, Font Awesome
- Fala com: cdn.jsdelivr.net, unpkg.com, registry.npmjs.org, www.npmjs.com
- Algumas funções: DepsAnalyzer, translateDesc, classifyDep, getCDNTag, hasCDN, analyze, addDep, renderSummary, setText, renderPkgTabs, setPkg, setFilter, filterDeps, renderDeps, renderDepCard

### js exportar js

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/08-exportar.js** — 27.6 KB, 774 linhas, 34 funções
- O que faz: "js/08-exportar.js */"
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Algumas funções: Exporter, updateSummary, setProgress, hideProgress, tick, addHistory, renderHistory, exportPlan, copyPlan, exportBugs, copyBugs, exportDeps, exportDepsJSON, copyDeps, exportRoutes

### js importar js

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/02-importar.js** — 25.2 KB, 746 linhas, 34 funções
- O que faz: "js/02-importar.js */"
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: loadLibs, Importer, getIcon, isTextFile, formatSize, showProgress, logProgress, hideProgress, initDropZone, openFolderPicker, openFilePicker, processFolderFiles, processFiles, processZip, processTar

### js integracao js

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/09-integracao.js** — 23.3 KB, 653 linhas, 33 funções
- O que faz: "js/09-integracao.js */"
- Usa: 💾 Salva no aparelho
- Algumas funções: Integration, init, updateClock, updateStatusBar, setupKeyboardShortcuts, setupGlobalDrop, showDropOverlay, hideDropOverlay, setupStateWatcher, onStateChange, markFlowDone, updateWelcomeFlow, updateBugBadge, patchShellToast, showToast

### js lab base js

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/11-lab-base.js** — 8.6 KB, 149 linhas, 24 funções
- O que faz: "js/11-lab-base.js */"
- Algumas funções: ehBinario, arquivos, binarios, lista, tipo, pasta, normalizar, raizComum, resolver, raizDoArquivo, resolverApelido, achar, tem, nomePacote, referencias

### js lab comparar js

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/15-lab-comparar.js** — 14.5 KB, 208 linhas, 18 funções
- O que faz: "js/15-lab-comparar.js */"
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Algumas funções: $, E, diff, norm, trechos, htmlDiff, mdDiff, tela, opcoes, entrada, mostrar, arquivos, colados, semTopo, projetos

### js lab desmontar js (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/94-lab-desmontar.js** ⭐ mais completa — 39.8 KB, 463 linhas, 42 funções
- O que faz: "js/18-lab-desmontar.js */"
- Usa: 🔊 Fala (TTS), 🎤 Ditado, 📄 PDF, 📝 Word, 🗜 ZIP, 🔎 OCR, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: jsPDF, pdf.js, JSZip, Tesseract, mammoth, CodeMirror
- Algumas funções: $, E, m, comPonte, explicar, lerJS, op, ehBiblioteca, nomesDoTopo, analisar, linhaDe, slug, picar, pad, nomeDoPedaco

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/18-lab-desmontar.js** — 39.8 KB, 462 linhas, 42 funções
- O que faz: "js/18-lab-desmontar.js */"
- Usa: 🔊 Fala (TTS), 🎤 Ditado, 📄 PDF, 📝 Word, 🗜 ZIP, 🔎 OCR, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: jsPDF, pdf.js, JSZip, Tesseract, mammoth, CodeMirror
- Algumas funções: $, E, m, comPonte, explicar, lerJS, op, ehBiblioteca, nomesDoTopo, analisar, linhaDe, slug, picar, pad, nomeDoPedaco

### js lab ferramentas js

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/16-lab-ferramentas.js** — 5.9 KB, 82 linhas, 9 funções
- O que faz: "js/16-lab-ferramentas.js */"
- Algumas funções: $, E, bytes, tela, cartao, achar, abrirAqui, telaPropria, kit
- 🚨 Tem marca da Replit (pode parar fora de lá).

### js lab mapa js (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/92-lab-mapa.js** ⭐ mais completa — 10.8 KB, 149 linhas, 17 funções
- O que faz: "js/12-lab-mapa.js */"
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Fala com: esm.sh
- Algumas funções: $, E, ic, tela, listar, detalhe, link, arvore, extrair, mermaid, id, relatorio, verCodigo, desmontar, previa

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/12-lab-mapa.js** — 10.7 KB, 148 linhas, 17 funções
- O que faz: "js/12-lab-mapa.js */"
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Fala com: esm.sh
- Algumas funções: $, E, ic, tela, listar, detalhe, link, arvore, extrair, mermaid, id, relatorio, verCodigo, desmontar, previa

### js lab pesquisa js

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/14-lab-pesquisa.js** — 9.8 KB, 160 linhas, 16 funções
- O que faz: "js/14-lab-pesquisa.js */"
- Fala com: registry.npmjs.org, api.npmjs.org, data.jsdelivr.com, cdn.jsdelivr.net, esm.sh, unpkg.com
- Algumas funções: W, kb, mil, json, enc, semInternet, dados, pesquisar, info, cdn, comparar, col, linha, alternativas, substitutos

### js lab previa js (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/93-lab-previa.js** ⭐ mais completa — 20.1 KB, 289 linhas, 25 funções
- O que faz: "js/13-lab-previa.js */"
- Bibliotecas: Tailwind
- Fala com: esm.sh, unpkg.com, cdn.tailwindcss.com, cdn.jsdelivr.net
- Algumas funções: $, E, pegarConversor, temJSX, urlPacote, blobURL, urlBinario, urlDe, prepararJS, reescreverImports, ehTailwindCSS, prepararCSS, m, montarPagina, candidatos

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/13-lab-previa.js** — 20.1 KB, 288 linhas, 25 funções
- O que faz: "js/13-lab-previa.js */"
- Bibliotecas: Tailwind
- Fala com: esm.sh, unpkg.com, cdn.tailwindcss.com, cdn.jsdelivr.net
- Algumas funções: $, E, pegarConversor, temJSX, urlPacote, blobURL, urlBinario, urlDe, prepararJS, reescreverImports, ehTailwindCSS, prepararCSS, m, montarPagina, candidatos

### js plano js

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/05-plano.js** — 27.7 KB, 717 linhas, 30 funções
- O que faz: "js/05-plano.js */"
- Bibliotecas: Tailwind
- Algumas funções: Planner, setPlanType, toggleSection, setProgress, hideProgress, tick, generate, genOverview, genTech, genStructure, genDeps, row, genRoutes, genBugs, genModules

### js scripts js

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/06-scripts.js** — 28.3 KB, 752 linhas, 16 funções
- O que faz: "js/06-scripts.js */"
- Usa: ☁️ Banco online
- Fala com: nodejs.org, raw.githubusercontent.com
- Algumas funções: ScriptGen, toggleOpt, setTab, generate, collectDirs, collectKeyFiles, genBAT, genSH, genPS1, genMakefile, dirs_for_make, buildPackageJSON, buildGitignore, buildEnvExample, renderScript

### js terminal js

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/07-terminal.js** — 27.5 KB, 784 linhas, 50 funções
- O que faz: "js/07-terminal.js */"
- Algumas funções: Terminal, initEnv, handleKey, runInput, runCmd, cmdHelp, cmdClear, cmdLs, cmdPwd, cmdCd, cmdCat, cmdEcho, cmdNode, cmdNpm, cmdNpx

### jszip min (12 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/lib/jszip.min.js** ⭐ mais completa — 95.3 KB, 14 linhas, 96 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

**client/public/ferramentas/meu-chat/js/lib/jszip.min.js** — 95.3 KB, 14 linhas, 96 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

**client/public/ferramentas/cacabug/ferramentas/ai-studio/lib/jszip.min.js** — 95.3 KB, 13 linhas, 96 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

**client/public/ferramentas/cacabug/ferramentas/lib/jszip.min.js** — 95.3 KB, 13 linhas, 96 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

**client/public/ferramentas/cacabug/lib/jszip.min.js** — 95.3 KB, 13 linhas, 96 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

**client/public/ferramentas/laboratorio-sk/ferramentas/lib/jszip.min.js** — 95.3 KB, 13 linhas, 96 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

**client/public/ferramentas/lib/jszip.min.js** — 95.3 KB, 13 linhas, 96 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

**client/public/ferramentas/mini-juridico/ferramentas/lib/jszip.min.js** — 95.3 KB, 13 linhas, 96 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

**client/public/ferramentas/mini-juridico/lib/jszip.min.js** — 95.3 KB, 13 linhas, 96 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

**client/public/ferramentas/mini-sk/js/lib/jszip.min.js** — 95.3 KB, 13 linhas, 96 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

**client/public/ferramentas/mini-sk/lib/jszip.min.js** — 95.3 KB, 13 linhas, 96 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

**client/public/ferramentas/um-por-um/js/lib/jszip.min.js** — 95.3 KB, 13 linhas, 96 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

### juntador de arquivos (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/juntador.html** ⭐ mais completa — 39.0 KB, 440 linhas, 46 funções
- O que faz: "Juntador de Arquivos" — telas/seções: 🧩 Juntador de Arquivos · 📋 Colar texto · ✏️ ' + esc(it.path) + ' · ' + esc(it.path) + ' · ' + esc(opt.titulo || 'Arquivos juntados') + ' — botões: ⤒ Arquivos · 📁 Pasta · 📋 Colar texto · Nome A→Z · Tipo · Pasta · Tamanho · Inverter · ☑ Todos · ☐ Nenhum
- Usa: 📝 Word, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Algumas funções: desligar, rol, desligar, rol, $, esc, uid, toast, ext, lang, isTexto, bytesFmt, linhas, decode, pareceBinario

**client/public/ferramentas/juntador.html** — 39.0 KB, 439 linhas, 46 funções
- O que faz: "Juntador de Arquivos" — telas/seções: 🧩 Juntador de Arquivos · 📋 Colar texto · ✏️ ' + esc(it.path) + ' · ' + esc(it.path) + ' · ' + esc(opt.titulo || 'Arquivos juntados') + ' — botões: ⤒ Arquivos · 📁 Pasta · 📋 Colar texto · Nome A→Z · Tipo · Pasta · Tamanho · Inverter · ☑ Todos · ☐ Nenhum
- Usa: 📝 Word, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Algumas funções: desligar, rol, desligar, rol, $, esc, uid, toast, ext, lang, isTexto, bytesFmt, linhas, decode, pareceBinario

### juntador de projetos plus

**client/public/ferramentas/cacabug/ferramentas/juntador-plus.js** — 31.4 KB, 3 linhas, 21 funções
- O que faz: "Juntador de Projetos — Plus" — telas/seções: 🔧 Juntador de Projetos — Plus · 📁 1. Adicione os arquivos do projeto · ⚙️ 2. Opções de junção · 🚀 3. Juntar tudo · 🔍 Página por página: estica ou trava? — botões: ⚡ Juntar Arquivos · 🔍 O que estica / trava · 🗑️ Limpar · 🧪 Testar agora (abre e mostra os erros) · 👁 Prévia · ⬇️ Baixar HTML Unificado · 📋 Copiar Código · 📤 Enviar · ⭐ Principal · ↑
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: $, esc, fmt, ICO, por, adicionar, render, log, pega, resolver, acha, b64, rola, opcoesCor, corrigir

### juntar mds

**client/public/ferramentas/cacabug/ferramentas/juntar-mds.js** — 15.1 KB, 3 linhas, 15 funções
- O que faz: "Juntar MDs" — telas/seções: 📚 Juntar MDs num só · 1. Escolha os arquivos · 2. Como juntar · 3. Pronto · 🗂 Projeto inteiro (pasta grande, até 10 GB) — pelo Termux — botões: 🌓 · 🗑 Limpar lista · ⬇ Baixar o MD único · 📋 Copiar · 📤 Compartilhar · 📋 Copiar comando · 📋 Copiar comando do Termux · 📋 Copiar comando do PC · ▲ · ▼
- Usa: 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Algumas funções: $, aviso, ler, gravar, tema, ehMd, natural, carregarJSZip, receber, desenhar, ancora, juntar, nomeArq, copiarTexto, montarP

### kbd

**client/src/components/ui/kbd.tsx** — 862 B, 29 linhas, 2 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: Kbd, KbdGroup

### kit de receitas sk

**client/public/ferramentas/kit-receitas.html** — 575.9 KB, 53 linhas, 106 funções
- O que faz: "🧰 Kit de Receitas SK" — telas/seções: 🧰 Kit de Receitas SK · 1. Baixar · 2. Instalar (uma vez só) · 3. Usar · As receitas — botões: ⬇ Pacote completo (.zip) · ⬇ Só o kit do AI Studio (.json) · ⬇ LEIA-ME.md · 📋 Copiar · ⌨️ Copiar comando (celular) · 📋 Copiar código · ⬇ Baixar
- Usa: 📝 Word, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip, mammoth
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, schemas.openxmlformats.org
- Algumas funções: desligar, rol, s, u, o, h, A, n, s, n, f, s, n, s, h
- 🚨 Tem marca da Replit (pode parar fora de lá).

### kit do banco que o mini sk põe nos projetos banco conta js e banco entrar js

**client/public/ferramentas/mini-sk/js/lib/banco-kit.js** — 13.6 KB, 6 linhas, 37 funções
- O que faz: "Kit do banco que o Mini SK põe nos projetos (banco/conta.js e banco/entrar.js)."
- Usa: 💾 Salva no aparelho
- Algumas funções: ler, gravar, semBarra, cfg, configurado, salvarCfg, erroLegivel, pedir, auth, guardarSessao, pegarJwt, jwt, criarConta, entrar, sair

### kit l kit botões prontos um toque e vai resultado na pasta d

**client/public/ferramentas/um-por-um/js/57-kit.js** — 15.6 KB, 89 linhas, 17 funções
- O que faz: "57-kit (24/12-L) · 🧰 KIT — botões prontos, um toque e vai (resultado na pasta D"
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Fala com: cdn.jsdelivr.net
- Algumas funções: lib, arqs, st, juntarMD, equilibrio, checarUm, resolver, importsQuebrados, existe, checar, tsx2js, htmlGrande, separarHTML, assinatura, modularizar

### kits

**client/public/ferramentas/meu-chat/js/89-kits.js** — 15.7 KB, 167 linhas, 16 funções
- O que faz: "========================================================================="
- Usa: 🔊 Fala (TTS), 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: $, pausa, K, zipLib, escolher, arquivosDoProjeto, PC, q, mandarProjetoPC, mandarProjeto, ver, pintar, partes, pCaixa, painel

### kits do terminal embutidos gerado funcionam mesmo abrindo o caça bug como ar

**client/public/ferramentas/cacabug/js/lib/kits-embutidos.js** — 47.7 KB, 3 linhas, 16 funções
- O que faz: "Kits do terminal embutidos (gerado) — funcionam mesmo abrindo o Caça-Bug como ar"
- Usa: 📝 Word, 📲 Instalável (PWA)
- Algumas funções: $, H, esc, data, aviso, api, acompanhar, pintar, resumo, quemFica, repetidos, rodape, grandes, apks, download
- 🚨 Tem marca da Replit (pode parar fora de lá).

### kits do terminal meu chat voz servir juntar dividir faxina embutidos (3 versões)

**client/public/ferramentas/ai-studio/js/kits-terminal.js** ⭐ mais completa — 49.1 KB, 3 linhas, 16 funções
- O que faz: "Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — embutidos */"
- Usa: 🔊 Fala (TTS), 📝 Word
- Algumas funções: $, H, esc, data, aviso, api, acompanhar, pintar, resumo, quemFica, repetidos, rodape, grandes, apks, download
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/kits-terminal.js** — 49.1 KB, 3 linhas, 16 funções
- O que faz: "Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — embutidos */"
- Usa: 🔊 Fala (TTS), 📝 Word
- Algumas funções: $, H, esc, data, aviso, api, acompanhar, pintar, resumo, quemFica, repetidos, rodape, grandes, apks, download
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/meu-chat/js/lib/kits-terminal.js** — 49.1 KB, 3 linhas, 16 funções
- O que faz: "Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — embutidos */"
- Usa: 🔊 Fala (TTS), 📝 Word
- Algumas funções: $, H, esc, data, aviso, api, acompanhar, pintar, resumo, quemFica, repetidos, rodape, grandes, apks, download
- 🚨 Tem marca da Replit (pode parar fora de lá).

### lab base js veio do laboratório antigo o que ele entende como um arquivo

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/91-lab-base.js** — 8.4 KB, 146 linhas, 24 funções
- O que faz: "91-lab-base.js (veio do Laboratório antigo) — o que ele entende como "um arquivo"
- Algumas funções: ehBinario, arquivos, binarios, lista, tipo, pasta, normalizar, raizComum, resolver, raizDoArquivo, resolverApelido, achar, tem, nomePacote, referencias

### lab termux

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/js/17-lab-termux.js** — 40.8 KB, 379 linhas, 46 funções
- O que faz: "========================================================================="
- Usa: 🔊 Fala (TTS), 💾 Salva no aparelho
- Fala com: cdn.jsdelivr.net
- Algumas funções: PC, $, E, espera, status, pst, carregarScript, carregarCss, prepararTela, ir, escreverTela, enviar, tamanho, ligado, conectar

### label

**client/src/components/ui/label.tsx** — 724 B, 27 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### laboratorio

**client/public/ferramentas/mini-sk/js/lib/suas/laboratorio.js** — 448.5 KB, 3 linhas, 350 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🤖 IA, 📝 Word, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip, React, Tailwind
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com, api.groq.com, openrouter.ai, api.openai.com, api.deepseek.com, api.mistral.ai, api.perplexity.ai, api.x.ai, generativelanguage.googleapis.com, api.anthropic.com, laboratorio-html.local
- Algumas funções: $, esc, msg, nome, resumo, marcar, naFonte, noPalco, palco, textoLimpo, carregar, montarParaVer, ler, mostrar, destacar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### laboratório (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/index.html** ⭐ mais completa — 140.5 KB, 4115 linhas, 4 funções
- O que faz: "🔬 Laboratório 2" — telas/seções: 🔬 Laboratório 2 · 📦 Importar Projeto · 🧩 Dependências · 🔍 Analisador de Código · 🛣️ Rotas de API — botões: ☰ · 🏠 Início · 📦 Importar Projeto ! · 📁 Explorador 0 · 🧩 Dependências 0 · 🔍 Analisador 0 · 🛣️ Rotas de API 0 · 🌐 Alternativas CDN · 🗺️ Mapa de ligações · 🧪 Prévia
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Algumas funções: desligar, rol, desligar, rol
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/index.html** — 10.4 KB, 137 linhas, 4 funções
- O que faz: "Laboratório" — telas/seções: 🔬 Laboratório · Importar um projeto · Meus projetos — botões: ➕ Importar · 📂 Projetos · 🗺️ Plano macro · ⚖️ Comparar A × B · 🔪 Desmontar · 🔗 Mapa · ✏️ Editar · 🧪 Prévia · ✂️ Fatiador · ♻️ Recuperar
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Algumas funções: desligar, rol, desligar, rol
- 📎 Depende de arquivos .js separados (precisa deles junto).

### laboratório 96e editar js editar

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/96e-editar.js** — 9.0 KB, 89 linhas, 9 funções
- O que faz: "Laboratório — 96e-editar.js: ✏️ EDITAR (04/12)"
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: $, el, proj, textos, salvarProjeto, tela, pintarLista, abrir, achar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### laboratório 96f ponte studio js c

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/96f-ponte-studio.js** — 871 B, 21 linhas, 0 funções
- O que faz: "Laboratório — 96f-ponte-studio.js (04/12-C)"

### laboratório 96g repo js o repositório do github como banco sk rep

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/96g-repo.js** — 1.4 KB, 19 linhas, 1 funções
- O que faz: "Laboratório — 96g-repo.js (05/12): ☁️ o repositório do GitHub como banco (SK_REP"
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: dia

### laboratório 98w desembrulhar js desembrulhar tira de volta os códigos ht

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98w-desembrulhar.js** — 11.9 KB, 127 linhas, 13 funções
- O que faz: "Laboratório — 98w-desembrulhar.js: 📦 DESEMBRULHAR — tira de volta os códigos HT"
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Algumas funções: ehHTML, pareceB64, deB64, tituloDe, procurarNoJS, op, andar, procurar, rec, desembrulhar, add, tela, rodar

### laboratório 98x raiox js raio x de apk e de exe e de zip de projeto

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98x-raiox.js** — 26.9 KB, 236 linhas, 12 funções
- O que faz: "Laboratório — 98x-raiox.js: 🔍 RAIO-X DE APK e de .EXE (e de zip de projeto)"
- Usa: 🔊 Fala (TTS), 🎤 Ditado, 📄 PDF, 📝 Word, 🗜 ZIP, 🔎 OCR, ⚖️ DJEN/CNJ/tribunal, ☁️ Banco online, 📂 Abre arquivos
- Bibliotecas: jsPDF, pdf.js, JSZip, Tesseract, mammoth, docx, Tailwind, Firebase
- Algumas funções: mascara, kb, examinar, tam, tem, inflar, textoAscii, examinarExe, busca, temTexto, tela, mostrar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### laboratório 98x2 raiox mais js raio x parte tirar informação

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98x2-raiox-mais.js** — 13.3 KB, 190 linhas, 16 funções
- O que faz: "Laboratório — 98x2-raiox-mais.js: 🔍 RAIO-X, parte 2 (17/11) — tirar informação"
- Algumas funções: literais, pareceClasse, frasesDe, promptsDe, limparCaminho, originaisDe, desembolar, ind, quebrou, nl, analisar, andar, conjunto, dif, comparar

### laboratório 98y grupos js grupos seus códigos html trabalhando juntos a

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98y-grupos.js** — 17.0 KB, 154 linhas, 19 funções
- O que faz: "Laboratório — 98y-grupos.js: 🧩 GRUPOS — seus códigos HTML trabalhando JUNTOS (a"
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Algumas funções: grupos, grupo, ferramentas, mesa, nomeLimpo, ehTexto, salvar, cap, pega, comTomada, arquivoDaMesa, quadro, entregar, colarTexto, relatorio

### laboratório 98z navegar js barrinha no topo ao lado da versão com voltar

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/98z-navegar.js** — 2.3 KB, 31 linhas, 4 funções
- O que faz: "Laboratório — 98z-navegar.js: barrinha NO TOPO (ao lado da versão) com ⬅ voltar"
- Usa: 💾 Salva no aparelho
- Algumas funções: aplicar, pintar, ir, montar

### laboratório analise js lê o projeto inteiro vários arquivos ou um html só (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/30-analise.js** ⭐ mais completa — 20.5 KB, 178 linhas, 12 funções
- O que faz: "Laboratório — 30-analise.js: lê o projeto INTEIRO (vários arquivos ou um HTML só"
- Usa: 🔊 Fala (TTS), 🎤 Ditado, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip
- Algumas funções: explicar, tipoArq, ehBiblioteca, linhaDe, lerJS, op, analisarCodigo, importsPorTexto, resolver, tenta, prob, tem

**client/public/ferramentas/mini-sk/js/lib/lab/30-analise.js** — 20.5 KB, 177 linhas, 12 funções
- O que faz: "Laboratório — 30-analise.js: lê o projeto INTEIRO (vários arquivos ou um HTML só"
- Usa: 🔊 Fala (TTS), 🎤 Ditado, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip
- Algumas funções: explicar, tipoArq, ehBiblioteca, linhaDe, lerJS, op, analisarCodigo, importsPorTexto, resolver, tenta, prob, tem

### laboratório app js liga as telas o projeto escolhido lá em cima vale para

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/99-app.js** — 7.4 KB, 70 linhas, 7 funções
- O que faz: "Laboratório — 99-app.js: liga as telas. O projeto escolhido lá em cima vale para"
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: opcoes, pintarSelects, irAba, pintarProjetos, pintarPlano, pintar, rodar

### laboratório banco js os projetos guardados no aparelho indexeddb cada u

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/10-banco.js** — 1.6 KB, 25 linhas, 2 funções
- O que faz: "Laboratório — 10-banco.js: os projetos guardados no aparelho (IndexedDB), cada u"
- Usa: 💾 Salva no aparelho
- Algumas funções: abrir, tx

### laboratório base js peças comuns lb

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/00-base.js** — 2.6 KB, 28 linhas, 0 funções
- O que faz: "Laboratório — 00-base.js: peças comuns (LB). */"

### laboratório comparar js a o que funciona b o que não funciona la (2 versões)

**client/public/ferramentas/mini-sk/js/lib/lab/50-comparar.js** ⭐ mais completa — 12.7 KB, 131 linhas, 8 funções
- O que faz: "Laboratório — 50-comparar.js: ⚖️ A (o que funciona) × B (o que não funciona), la"
- Algumas funções: diff, norm, ladoAlado, lin, norm, chave, par, linhaF

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/50-comparar.js** — 11.5 KB, 119 linhas, 7 funções
- O que faz: "Laboratório — 50-comparar.js: ⚖️ A (o que funciona) × B (o que não funciona), la"
- Algumas funções: diff, norm, ladoAlado, lin, norm, chave, linhaF

### laboratório ferramentas js as suas ferramentas num lugar só

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/60-ferramentas.js** — 17.1 KB, 176 linhas, 15 funções
- O que faz: "Laboratório — 60-ferramentas.js: 🧰 AS SUAS FERRAMENTAS NUM LUGAR SÓ."
- Usa: 🗜 ZIP, ☁️ Banco online
- Bibliotecas: JSZip
- Algumas funções: el, achar, cartao, tela, abrir, podeMandar, zipDoProjeto, soltos, tipo, mandar, encaixar, PCx, botaoRodar, rodar, kit
- 🚨 Tem marca da Replit (pode parar fora de lá).

### laboratório html (4 versões)

**client/public/ferramentas/cacabug/ferramentas/laboratorio-html.js** ⭐ mais completa — 447.6 KB, 3 linhas, 350 funções
- O que faz: "🧪 Laboratório HTML" — telas/seções: Jogue aqui o seu projeto · ♻️ Restaurador Universal v21/11-A · O que eu reconheci · Leitor Universal de Arquivos · Arraste seu arquivo aqui ou clique para selecionar — botões: ↩ Desfazer · 📥 Abrir · ➕ · ⬇ ZIP · 📤 · 🗑 · 🎯 Ver e mudar · 🔧 Consertar · ⚛️ React · 🔎 Procurar e trocar
- Usa: 🤖 IA, 📝 Word, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip, React, Tailwind
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com, api.groq.com, openrouter.ai, api.openai.com, api.deepseek.com, api.mistral.ai, api.perplexity.ai, api.x.ai, generativelanguage.googleapis.com, api.anthropic.com, laboratorio-html.local
- Algumas funções: $, esc, msg, nome, resumo, marcar, naFonte, noPalco, palco, textoLimpo, carregar, montarParaVer, ler, mostrar, destacar
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-html.html** — 436.7 KB, 937 linhas, 354 funções
- O que faz: "🧪 Laboratório HTML" — telas/seções: Jogue aqui o seu projeto · ♻️ Restaurador Universal v21/11-A · O que eu reconheci · Leitor Universal de Arquivos · Arraste seu arquivo aqui ou clique para selecionar — botões: ↩ Desfazer · 📥 Abrir · ➕ · ⬇ ZIP · 📤 · 🗑 · 🎯 Ver e mudar · 🔧 Consertar · ⚛️ React · 🔎 Procurar e trocar
- Usa: 🤖 IA, 📝 Word, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip, React, Tailwind
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com, api.groq.com, openrouter.ai, api.openai.com, api.deepseek.com, api.mistral.ai, api.perplexity.ai, api.x.ai, generativelanguage.googleapis.com, api.anthropic.com, laboratorio-html.local
- Algumas funções: $, esc, msg, nome, resumo, marcar, naFonte, noPalco, palco, textoLimpo, carregar, montarParaVer, ler, mostrar, destacar
- 🚨 Tem marca da Replit (pode parar fora de lá).
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio.html** — 80.9 KB, 826 linhas, 54 funções
- O que faz: "Laboratório HTML" — telas/seções: Advocacia Previdenciária · Aposentadoria · BPC / LOAS · Revisões · 👆 Toque em qualquer pedaço da página — botões: 🔍 Mexer no visual · 📘 Aprender · 📝 Código · Fale comigo no WhatsApp · 🎯 Escolher tocando: ligado · 📱 Ver como celular · ↶ Desfazer · 📂 Abrir arquivo .html · 📋 Colar código · ⬇ Baixar como ficou
- Usa: 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Fala com: wa.me, picsum.photos
- Algumas funções: desligar, rol, desligar, rol, separar, ler, cssDosAjustes, regra, completo, guardar, ok, caminho, limpo, info, marcar

**client/public/ferramentas/laboratorio.html** — 80.7 KB, 825 linhas, 54 funções
- O que faz: "Laboratório HTML" — telas/seções: Advocacia Previdenciária · Aposentadoria · BPC / LOAS · Revisões · 👆 Toque em qualquer pedaço da página — botões: 🔍 Mexer no visual · 📘 Aprender · 📝 Código · Fale comigo no WhatsApp · 🎯 Escolher tocando: ligado · 📱 Ver como celular · ↶ Desfazer · 📂 Abrir arquivo .html · 📋 Colar código · ⬇ Baixar como ficou
- Usa: 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Fala com: wa.me, picsum.photos
- Algumas funções: desligar, rol, desligar, rol, separar, ler, cssDosAjustes, regra, completo, guardar, ok, caminho, limpo, info, marcar

### laboratório ia js ia o meu chat aqui dentro chat livre do jeito da

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/70-ia.js** — 5.4 KB, 63 linhas, 8 funções
- O que faz: "Laboratório — 70-ia.js: 🤖 IA — o MEU CHAT aqui dentro (chat livre, do jeito da"
- Algumas funções: quadro, mandar, esconderChaves, colar, tela, pintarNome, acao, pintar

### laboratório importar js traz um projeto zip tar gz pasta um html só

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/20-importar.js** — 4.8 KB, 65 linhas, 8 funções
- O que faz: "Laboratório — 20-importar.js: traz um projeto (.zip, .tar.gz, pasta, um HTML só,"
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: decodificar, registro, semTopo, lerTar, str, deCompactado, guardar, nomeSem

### laboratório lab ponte js a tomada que deixa as ferramentas do laboratóri

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/90-lab-ponte.js** — 2.8 KB, 49 linhas, 2 funções
- O que faz: "Laboratório — 90-lab-ponte.js: a "tomada" que deixa as ferramentas do Laboratóri"
- Algumas funções: arquivosDoAtual, criarProjeto

### laboratório memoria js memória o caderno de cada projeto e um cadern

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/75-memoria.js** — 4.9 KB, 56 linhas, 5 funções
- O que faz: "Laboratório — 75-memoria.js: 📒 MEMÓRIA — o caderno de cada projeto (e um cadern"
- Usa: 💾 Salva no aparelho, 📂 Abre arquivos
- Algumas funções: chave, ler, gravar, idAtual, tela

### laboratório mudar e desmontar

**client/public/ferramentas/laboratorio-sk/ferramentas/desmontador-codigo.html** — 36.9 KB, 359 linhas, 39 funções
- O que faz: "Laboratório: mudar e desmontar" — telas/seções: 🧪 Laboratório: mudar e desmontar · 👆 Toque na parte que você quer · 🎨 Mudar esta parte · 🧩 A peça (para levar para outro código) · HTML — botões: Usar o código colado · 👆 Tocar, mudar e pegar · 🗺️ Mapa do código · 📦 Deixar modular · ⬆ Pegar a parte de fora (maior) · ↕ Virar "abre e fecha" · 🙈 Esconder / mostrar · ⧉ Duplicar · 🗑 Tirar esta parte · ✏️ Trocar o texto
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Algumas funções: desligar, rol, desligar, rol, $, esc, texto, frasesJS, pulaTexto, fecha, usaNome, analisar, abrirArquivos, pintarLista, cam
- 📎 Depende de arquivos .js separados (precisa deles junto).

### laboratório plano js o plano macro do projeto em md para ler aqui e par

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/40-plano.js** — 9.2 KB, 93 linhas, 4 funções
- O que faz: "Laboratório — 40-plano.js: o PLANO MACRO do projeto, em .md (para ler aqui e par"
- Algumas funções: arvore, andar, inl, cel

### laboratório recuperar js recuperador de backup

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/96-recuperar.js** — 18.0 KB, 178 linhas, 22 funções
- O que faz: "Laboratório — 96-recuperar.js: ♻️ RECUPERADOR DE BACKUP"
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Algumas funções: el, $, tirarSegredos, pareceCodigo, tipoDe, limpo, ehB64, deB64, talvezJSON, add, conversaMD, nomeDe, textoDe, linhaSecreta, andar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### laboratório sk

**client/public/ferramentas/laboratorio-sk/index.html** — 19.1 KB, 65 linhas, 13 funções
- O que faz: "Laboratório SK" — telas/seções: 🔬 Laboratório SK · '+g+' — botões: ← Voltar · 📥 Mandar · ↗ · '+esc(x.nome)+' '+esc(x.d)+'
- Usa: ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Algumas funções: desligar, rol, desligar, rol, $, semEsticar, esc, pintar, abrir, fechar, avisoM, injetar, nota
- 🚨 Tem marca da Replit (pode parar fora de lá).

### laboratório terminal js terminal de verdade com a mesma lógica do min

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/80-terminal.js** — 40.0 KB, 376 linhas, 44 funções
- O que faz: "Laboratório — 80-terminal.js: 💻 TERMINAL DE VERDADE — com a MESMA lógica do Min"
- Usa: 🔊 Fala (TTS), 💾 Salva no aparelho
- Fala com: cdn.jsdelivr.net
- Algumas funções: PC, $, E, espera, status, pst, carregarScript, carregarCss, prepararTela, ir, escreverTela, enviar, tamanho, ligado, conectar

### leitor md (2 versões)

**client/public/ferramentas/mini-juridico/ferramentas/leitor-md.html** ⭐ mais completa — 10.3 KB, 54 linhas, 10 funções
- O que faz: "Leitor MD" — botões: 📂 Abrir .md (ou o .zip do projeto) · 📋 Copiar o texto · 📋 · ⌨️ Terminal
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Algumas funções: desligar, rol, desligar, rol, ESC, mdHtml, inl, fechar, mostrar, juntar
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/cacabug/ferramentas/leitor-md.js** — 7.9 KB, 3 linhas, 6 funções
- O que faz: "Leitor MD" — botões: 📂 Abrir .md (ou o .zip do projeto) · 📋 Copiar o texto · 📋 · ⌨️ Terminal
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: ESC, mdHtml, inl, fechar, mostrar, juntar

### leitor md html

**client/public/ferramentas/mini-juridico/js/lib/ferr/leitor-md_html.js** — 7.6 KB, 3 linhas, 6 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: ESC, mdHtml, inl, fechar, mostrar, juntar

### leitor universal de arquivos (2 versões)

**client/public/ferramentas/cacabug/ferramentas/leitor-backup.js** ⭐ mais completa — 45.1 KB, 3 linhas, 31 funções
- O que faz: "📂 Leitor Universal de Arquivos" — telas/seções: Leitor Universal de Arquivos · Arraste seu arquivo aqui ou clique para selecionar · 📝 System Prompt · 💻 ${esc(tab.name || 'código_' + ti)} ${lang} · 🔑 Chaves de API — botões: 🔄 Novo arquivo · \n 📁 Selecionar Arquivo\n · 📊 Visão Geral · 💬 Conversas · 💻 Códigos · ⚙️ Configurações · 🧠 Memórias · 📄 Bruto · 📄 TXT · 📝 Markdown
- Usa: 📂 Abre arquivos
- Algumas funções: processFile, detectFormat, renderAll, renderAIStudio, renderMsg, renderChatGPT, renderMessages, renderGenericJSON, renderText, renderRaw, showTab, toggleConv, resetApp, esc, escJS

**client/public/ferramentas/cacabug/ferramentas/leitor.js** — 45.1 KB, 3 linhas, 31 funções
- O que faz: "📂 Leitor Universal de Arquivos" — telas/seções: Leitor Universal de Arquivos · Arraste seu arquivo aqui ou clique para selecionar · 📝 System Prompt · 💻 ${esc(tab.name || 'código_' + ti)} ${lang} · 🔑 Chaves de API — botões: 🔄 Novo arquivo · \n 📁 Selecionar Arquivo\n · 📊 Visão Geral · 💬 Conversas · 💻 Códigos · ⚙️ Configurações · 🧠 Memórias · 📄 Bruto · 📄 TXT · 📝 Markdown
- Usa: 📂 Abre arquivos
- Algumas funções: processFile, detectFormat, renderAll, renderAIStudio, renderMsg, renderChatGPT, renderMessages, renderGenericJSON, renderText, renderRaw, showTab, toggleConv, resetApp, esc, escJS

### lib acorn min js

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/lib/acorn.min.js** — 125.2 KB, 11 linhas, 64 funções
- O que faz: "lib/acorn.min.js */"
- Algumas funções: _e, L, O, A, v, G, ze, M, B, Ae, Ot, Bt, Ne, Ut, ce

### lib jszip min js

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/lib/jszip.min.js** — 95.4 KB, 15 linhas, 96 funções
- O que faz: "lib/jszip.min.js */"
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

### lib pako min js (2 versões)

**client/public/ferramentas/cacabug/lib/pako.min.js** ⭐ mais completa — 44.9 KB, 3 linhas, 49 funções
- O que faz: "lib/pako.min.js */"
- Algumas funções: r, h, c, i, s, o, d, N, O, D, I, U, T, F, L

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/laboratorio2/lib/pako.min.js** — 44.9 KB, 3 linhas, 49 funções
- O que faz: "lib/pako.min.js */"
- Algumas funções: r, h, c, i, s, o, d, N, O, D, I, U, T, F, L

### limpa projeto

**client/public/ferramentas/cacabug/ferramentas/limpa-projeto.js** — 18.7 KB, 3 linhas, 13 funções
- O que faz: "Limpa Projeto" — telas/seções: 🧽 Limpa Projeto · 📦 Baixar o projeto limpo — botões: 📦 Escolher o .zip · 📁 Escolher a pasta · 📦 Baixar o .zip limpo · ☑ todos · ☐ nenhum
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: $, esc, fmt, pausa, indiceZip, u64, bytesDe, st, analisar, resolver, tentar, pintar, soma
- 🚨 Tem marca da Replit (pode parar fora de lá).

### limpador de processos

**client/public/ferramentas/mini-juridico/ferramentas/limpador.html** — 95.0 KB, 978 linhas, 72 funções
- O que faz: "Limpador de Processos" — telas/seções: Limpador de Processos · Arquivos do processo · Limpeza · Antes · Depois — botões: Ver exemplo · Parar leitura · Todas · ⬇ Baixar o índice · Copiar o índice · Criar regra · Ver o que minhas regras pegam · ✅ Usar · 💾 Salvar como… · 🗑 Apagar
- Usa: 🤖 IA, 🔊 Fala (TTS), 📄 PDF, 🔎 OCR, ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: pdf.js, Tesseract
- Fala com: cdnjs.cloudflare.com, cdn.jsdelivr.net, api.exemplo.com, api.groq.com, openrouter.ai, openapi.monica.im, api.openai.com, api.deepseek.com, api.mistral.ai, generativelanguage.googleapis.com, pje.tjmg.jus.br
- Algumas funções: desligar, rol, desligar, rol, $, esc, fmt, linhasDaPagina, lerPdf, lerTxt, progresso, adicionar, L, regrasAtivas, minhasRegras

### limpador html

**client/public/ferramentas/mini-juridico/js/lib/ferr/limpador_html.js** — 95.0 KB, 3 linhas, 68 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🤖 IA, 🔊 Fala (TTS), 📄 PDF, 🔎 OCR, ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho
- Bibliotecas: pdf.js, Tesseract
- Fala com: cdnjs.cloudflare.com, cdn.jsdelivr.net, api.exemplo.com, api.groq.com, openrouter.ai, openapi.monica.im, api.openai.com, api.deepseek.com, api.mistral.ai, generativelanguage.googleapis.com, pje.tjmg.jus.br
- Algumas funções: $, esc, fmt, linhasDaPagina, lerPdf, lerTxt, progresso, adicionar, L, regrasAtivas, minhasRegras, normLinha, acharRepetidas, nivelLinha, nucleo

### limpo

**client/public/ferramentas/cacabug/js/46-limpo.js** — 6.6 KB, 92 linhas, 6 funções
- O que faz: "========================================================================="
- Algumas funções: raizDe, medir, abrir, marcados, conta, gerar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### lista

**client/public/ferramentas/mini-sk/js/lib/suas/lista.js** — 599 B, 2 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### lista das ferramentas sem ia usada pela mesa

**client/public/ferramentas/meu-chat/js/lib/ferramentas-lista.js** — 2.5 KB, 3 linhas, 0 funções
- O que faz: "lista das ferramentas sem IA (20/11) — usada pela 🧰 Mesa */"
- 🚨 Tem marca da Replit (pode parar fora de lá).

### lista innerhtml n p scripts checked n pref get scripts false painel hidden false n painel fechar onclick painel hidden true painel addeventlistener click e if e target painel painel hidden true function textoatual if n atual return if n atual textovisto n leitura hidden return n atual textovisto const r n lerprincipal new domparser parsefromstring n atual htmlvisto n atual html text html n atual url return r titulo r titulo n n r texto n nfonte n atual url const titulo n atual if n atual n aviso abra uma página primeiro return false return true n p fav onclick if precisa return const nome prompt nome do favorito titulo slice if nome return const l favs l push nome trim n atual url n pref set favs l pintarfavs n aviso favorito salvo para tirar segure o dedo nele ok n p guardar onclick async if precisa return await n banco guarda url n atual url titulo titulo html n atual html traduzida n traduzir checked n atual htmlvisto quando date now n aviso página guardada abre mesmo sem internet em páginas guardadas ok n p guardadas onclick async const ps await n banco todas filter p p url ultima sort a b b quando a quando lista innerhtml páginas guardadas ps length ps length ps map p n esc p titulo p url n esc p url new date p quando tolocalestring pt br join nenhuma ainda use guardar n p historico onclick const h n pref get historico lista innerhtml histórico h length h map x n esc x t n esc x u join limpar histórico vazio lista addeventlistener click async e const b e target closest button if b return if b id limpar hist if confirm limpar o histórico n pref set historico lista innerhtml return if b dataset u painel hidden true n navegar b dataset u else if b dataset g const p await n banco pega b dataset g if p painel hidden true n navegar p url pronto html p html via guardada no aparelho final p url else if b dataset tira if confirm apagar esta página guardada await n banco tira b dataset tira n p guardadas click n p baixar txt onclick if precisa n baixar new blob textoatual type text plain charset utf n nomearq titulo txt n p baixar html onclick if precisa return const h n leitura hidden n esc titulo (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/navegador-sk/js/50-guardar.js** ⭐ mais completa — 5.9 KB, 78 linhas, 5 funções
- O que faz: "]*>([^ { lista.innerHTML = ''; N.$('#p-scripts').checked = N.pref.get('scripts', false); painel.hidden = false; }; N.$('#painel-fechar').onclick = () => { painel.hidden = true; }; painel.addEventListener('click', (e) => { if (e.target === painel) painel.hidden = true; }); function textoAtual() { if (!N.atual) return ''; if (N.atual.textoVisto && !N.$('#leitura').hidden) return N.atual.textoVisto; const r = N.lerPrincipal(new DOMParser().parseFromString(N.atual.htmlVisto || N.atual.html, 'text/html'), N.atual.url); return (r.titulo ? r.titulo + '\n\n' : '') + r.texto + '\n\nFonte: ' + N.atual.url; } const titulo = () => N.atual ? ((/ ]*>([^ { if (!N.atual) { N.aviso('Abra uma página primeiro.'); return false; } return true; }; N.$('#p-fav').onclick = () => { if (!precisa()) return; const nome = prompt('Nome do favorito:', titulo().slice(0, 30)); if (!nome) return; const l = favs(); l.push([nome.trim(), N.atual.url]); N.pref.set('favs', l); pintarFavs(); N.aviso('⭐ Favorito salvo. (Para tirar, segure o dedo nele.)', 'ok'); }; N.$('#p-guardar').onclick = async () => { if (!precisa()) return; await N.banco.guarda({ url: N.atual.url, titulo: titulo(), html: N.atual.html, traduzida: N.$('#traduzir').checked ? (N.atual.htmlVisto || '') : '', quando: Date.now() }); N.aviso('📌 Página guardada. Abre mesmo sem internet em 🗂️ Páginas guardadas.', 'ok', 5000); }; N.$('#p-guardadas').onclick = async () => { const ps = (await N.banco.todas()).filter((p) => p.url !== '__ultima').sort((a, b) => b.quando - a.quando); lista.innerHTML = ' 🗂️ Páginas guardadas (' + ps.length + ') ' + (ps.length ? ps.map((p) => ' ' + N.esc(p.titulo || p.url) + ' ' + N.esc(p.url) + ' · ' + new Date(p.quando).toLocaleString('pt-BR') + ' 🗑 ').join('') : ' Nenhuma ainda. Use 📌 Guardar. '); }; N.$('#p-historico').onclick = () => { const h = N.pref.get('historico', []); lista.innerHTML = ' 🕐 Histórico ' + (h.length ? h.map((x) => ' ' + N.esc(x.t) + ' ' + N.esc(x.u) + ' ').join('') + ' 🧹 Limpar histórico ' : ' Vazio. '); }; lista.addEventListener('click', async (e) => { const b = e.target.closest('button'); if (!b) return; if (b.id === 'limpar-hist') { if (confirm('Limpar o histórico?')) { N.pref.set('historico', []); lista.innerHTML = ''; } return; } if (b.dataset.u) { painel.hidden = true; N.navegar(b.dataset.u); } else if (b.dataset.g) { const p = await N.banco.pega(b.dataset.g); if (p) { painel.hidden = true; N.navegar(p.url, { pronto: { html: p.html, via: 'guardada no aparelho', final: p.url } }); } } else if (b.dataset.tira) { if (confirm('Apagar esta página guardada?')) { await N.banco.tira(b.dataset.tira); N.$('#p-guardadas').click(); } } }); N.$('#p-baixar-txt').onclick = () => { if (precisa()) N.baixar(new Blob([textoAtual()], { type: 'text/plain;charset=utf-8' }), N.nomeArq(titulo()) + '.txt'); }; N.$('#p-baixar-html').onclick = () => { if (!precisa()) return; const h = !N.$('#leitura').hidden ? ' ' + N.esc(titulo()) + '"
- Usa: ⚖️ DJEN/CNJ/tribunal
- Fala com: www.tjmg.jus.br, www.stj.jus.br, portal.stf.jus.br, portal.trt3.jus.br, www.gov.br, www.planalto.gov.br, www.jusbrasil.com.br, pt.wikipedia.org
- Algumas funções: favs, pintarFavs, textoAtual, titulo, precisa

**client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/50-guardar.js** — 5.9 KB, 78 linhas, 5 funções
- O que faz: "]*>([^ { lista.innerHTML = ''; N.$('#p-scripts').checked = N.pref.get('scripts', false); painel.hidden = false; }; N.$('#painel-fechar').onclick = () => { painel.hidden = true; }; painel.addEventListener('click', (e) => { if (e.target === painel) painel.hidden = true; }); function textoAtual() { if (!N.atual) return ''; if (N.atual.textoVisto && !N.$('#leitura').hidden) return N.atual.textoVisto; const r = N.lerPrincipal(new DOMParser().parseFromString(N.atual.htmlVisto || N.atual.html, 'text/html'), N.atual.url); return (r.titulo ? r.titulo + '\n\n' : '') + r.texto + '\n\nFonte: ' + N.atual.url; } const titulo = () => N.atual ? ((/ ]*>([^ { if (!N.atual) { N.aviso('Abra uma página primeiro.'); return false; } return true; }; N.$('#p-fav').onclick = () => { if (!precisa()) return; const nome = prompt('Nome do favorito:', titulo().slice(0, 30)); if (!nome) return; const l = favs(); l.push([nome.trim(), N.atual.url]); N.pref.set('favs', l); pintarFavs(); N.aviso('⭐ Favorito salvo. (Para tirar, segure o dedo nele.)', 'ok'); }; N.$('#p-guardar').onclick = async () => { if (!precisa()) return; await N.banco.guarda({ url: N.atual.url, titulo: titulo(), html: N.atual.html, traduzida: N.$('#traduzir').checked ? (N.atual.htmlVisto || '') : '', quando: Date.now() }); N.aviso('📌 Página guardada. Abre mesmo sem internet em 🗂️ Páginas guardadas.', 'ok', 5000); }; N.$('#p-guardadas').onclick = async () => { const ps = (await N.banco.todas()).filter((p) => p.url !== '__ultima').sort((a, b) => b.quando - a.quando); lista.innerHTML = ' 🗂️ Páginas guardadas (' + ps.length + ') ' + (ps.length ? ps.map((p) => ' ' + N.esc(p.titulo || p.url) + ' ' + N.esc(p.url) + ' · ' + new Date(p.quando).toLocaleString('pt-BR') + ' 🗑 ').join('') : ' Nenhuma ainda. Use 📌 Guardar. '); }; N.$('#p-historico').onclick = () => { const h = N.pref.get('historico', []); lista.innerHTML = ' 🕐 Histórico ' + (h.length ? h.map((x) => ' ' + N.esc(x.t) + ' ' + N.esc(x.u) + ' ').join('') + ' 🧹 Limpar histórico ' : ' Vazio. '); }; lista.addEventListener('click', async (e) => { const b = e.target.closest('button'); if (!b) return; if (b.id === 'limpar-hist') { if (confirm('Limpar o histórico?')) { N.pref.set('historico', []); lista.innerHTML = ''; } return; } if (b.dataset.u) { painel.hidden = true; N.navegar(b.dataset.u); } else if (b.dataset.g) { const p = await N.banco.pega(b.dataset.g); if (p) { painel.hidden = true; N.navegar(p.url, { pronto: { html: p.html, via: 'guardada no aparelho', final: p.url } }); } } else if (b.dataset.tira) { if (confirm('Apagar esta página guardada?')) { await N.banco.tira(b.dataset.tira); N.$('#p-guardadas').click(); } } }); N.$('#p-baixar-txt').onclick = () => { if (precisa()) N.baixar(new Blob([textoAtual()], { type: 'text/plain;charset=utf-8' }), N.nomeArq(titulo()) + '.txt'); }; N.$('#p-baixar-html').onclick = () => { if (!precisa()) return; const h = !N.$('#leitura').hidden ? ' ' + N.esc(titulo()) + '"
- Usa: ⚖️ DJEN/CNJ/tribunal
- Fala com: www.tjmg.jus.br, www.stj.jus.br, portal.stf.jus.br, portal.trt3.jus.br, www.gov.br, www.planalto.gov.br, www.jusbrasil.com.br, pt.wikipedia.org
- Algumas funções: favs, pintarFavs, textoAtual, titulo, precisa

### logger

**server/lib/logger.ts** — 421 B, 21 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### logging

**server/app.ts** — 5.0 KB, 122 linhas, 0 funções
- O que faz: "── Logging ───────────────────────────────────────────────────────────────────"

### login

**client/src/pages/login.tsx** — 3.5 KB, 105 linhas, 2 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: LoginPage, handleSubmit

### mapa

**client/public/ferramentas/um-por-um/js/20-mapa.js** — 5.5 KB, 21 linhas, 8 funções
- O que faz: "20-mapa */"
- Algumas funções: dir, juntarCaminho, achar, resolver, aliasesDe, calcular, md, desenhar

### mapa completo de todos os tribunais brasileiros índice datajud

**server/routes/jurisprudencia.ts** — 14.2 KB, 349 linhas, 0 funções
- O que faz: "Mapa completo de todos os tribunais brasileiros → índice DataJud"
- Usa: 🤖 IA, ⚖️ DJEN/CNJ/tribunal
- Fala com: api-publica.datajud.cnj.jus.br, jurisprudencia.cnj.jus.br, api.openai.com

### mapa de rotas (2 versões)

**client/public/ferramentas/mini-juridico/ferramentas/mapa-rotas.html** ⭐ mais completa — 20.6 KB, 222 linhas, 19 funções
- O que faz: "Mapa de Rotas" — telas/seções: 🧭 Mapa de Rotas 🌙 — botões: 🌙 · ➕ Juntar o que colei · 🧭 Montar o mapa · 🧽 Começar de novo · 📋 Copiar o mapa · 📤 Compartilhar · ⬇ Baixar .md · ✂️ Dividir em partes (para a IA) · 📋 Copiar
- Usa: 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Algumas funções: desligar, rol, desligar, rol, $, pintaTema, limparSegredos, juntar, mostrarArqs, normal, extrair, pegar, esc, situacao, montarMD
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/cacabug/ferramentas/mapa-rotas.js** — 18.6 KB, 3 linhas, 15 funções
- O que faz: "Mapa de Rotas" — telas/seções: 🧭 Mapa de Rotas 🌙 — botões: 🌙 · ➕ Juntar o que colei · 🧭 Montar o mapa · 🧽 Começar de novo · 📋 Copiar o mapa · 📤 Compartilhar · ⬇ Baixar .md · ✂️ Dividir em partes (para a IA) · 📋 Copiar
- Usa: 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Algumas funções: $, pintaTema, limparSegredos, juntar, mostrarArqs, normal, extrair, pegar, esc, situacao, montarMD, pintar, copiar, nomeArq, baixar

### mapa rotas html

**client/public/ferramentas/mini-juridico/js/lib/ferr/mapa-rotas_html.js** — 18.3 KB, 3 linhas, 15 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Algumas funções: $, pintaTema, limparSegredos, juntar, mostrarArqs, normal, extrair, pegar, esc, situacao, montarMD, pintar, copiar, nomeArq, baixar

### mapeador de projeto (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/mapeador.html** ⭐ mais completa — 38.8 KB, 413 linhas, 38 funções
- O que faz: "🗺 Mapeador de Projeto" — botões: 📂 Abrir ZIP ou arquivos · ☰ Arquivos · Todos · JS/TS · HTML · CSS · 📑 Relatório · 🖼 PNG · 🗑 Limpar · ⇅
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Algumas funções: desligar, rol, desligar, rol, $, E, redimensionar, norm, dorme, abrir, lerAliases, tem, importsDe, ehLocal, resolver
- 🚨 Tem marca da Replit (pode parar fora de lá).
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/cacabug/ferramentas/mapeador.js** — 38.0 KB, 3 linhas, 36 funções
- O que faz: "🗺 Mapeador de Projeto" — botões: 📂 Abrir ZIP ou arquivos · ☰ Arquivos · Todos · JS/TS · HTML · CSS · 📑 Relatório · 🖼 PNG · 🗑 Limpar · ⇅
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: $, E, redimensionar, norm, dorme, abrir, lerAliases, tem, importsDe, ehLocal, resolver, classe, icone, cor, selo
- 🚨 Tem marca da Replit (pode parar fora de lá).

### md vivo ai studio o md aparece arrumado igual o mini sk e os bl (2 versões)

**client/public/ferramentas/ai-studio/js/md-vivo.js** ⭐ mais completa — 5.8 KB, 45 linhas, 6 funções
- O que faz: "📑 MD VIVO — AI Studio (17/12): o .md aparece arrumado (igual o Mini SK) e os bl"
- Algumas funções: ESC, mdHtml, inl, fechar, terminal, toast

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/md-vivo.js** — 5.8 KB, 45 linhas, 6 funções
- O que faz: "📑 MD VIVO — AI Studio (17/12): o .md aparece arrumado (igual o Mini SK) e os bl"
- Algumas funções: ESC, mdHtml, inl, fechar, terminal, toast

### medidor de imagem (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/medidor-imagem.html** ⭐ mais completa — 13.2 KB, 124 linhas, 14 funções
- O que faz: "Medidor de Imagem" — telas/seções: Medidor de Imagem · ' + E(it.nome) + ' — botões: 👁 Ver como a IA recebe (Média) · 👁 Ver na Alta (768) · ✕ Fechar
- Usa: 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Algumas funções: desligar, rol, $, E, fmt, kb, caber, gemini, claude, openai, abrirImagem, versao, linhas, pintar

**client/public/ferramentas/cacabug/ferramentas/medidor-imagem.js** — 12.0 KB, 3 linhas, 12 funções
- O que faz: "Medidor de Imagem" — telas/seções: Medidor de Imagem · ' + E(it.nome) + ' — botões: 👁 Ver como a IA recebe (Média) · 👁 Ver na Alta (768) · ✕ Fechar
- Algumas funções: $, E, fmt, kb, caber, gemini, claude, openai, abrirImagem, versao, linhas, pintar

### medidor js mostra quanto vai para a ia em cada pedido e deixa econ

**client/public/medidor.js** — 7.4 KB, 93 linhas, 4 funções
- O que faz: "📏 medidor.js (20/12) — mostra QUANTO vai para a IA em cada pedido, e deixa econ"
- Usa: 💾 Salva no aparelho
- Algumas funções: economizar, medir, pintarBotao, abrir

### menubar

**client/src/components/ui/menubar.tsx** — 8.4 KB, 255 linhas, 6 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: MenubarMenu, MenubarGroup, MenubarPortal, MenubarRadioGroup, MenubarSub, MenubarShortcut

### mesa lb esc pecas map x x nome join

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/97-brincar.js** — 31.6 KB, 249 linhas, 33 funções
- O que faz: "Mesa: ' + LB.esc(pecas.map((x) => x.nome).join(' + ')) + '"
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip
- Algumas funções: el, $, caixa, brinquedos, nomeCurto, limpo, ICONE, normal, guardar, familias, raiz, tri, simCurto, sim, ext

### mesa medidor de imagem html preparador pprinfs html conversor html

**client/public/ferramentas/cacabug/ferramentas/imagem.js** — 67.6 KB, 3 linhas, 38 funções
- O que faz: "Mesa: Medidor-de-Imagem.html + Preparador-pprinfs.html + Conversor-1.html" — botões: 📤 Pegar texto · 📥 Colar aqui
- Usa: 🔎 OCR, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: Tesseract
- Fala com: cdn.jsdelivr.net
- Algumas funções: $, E, fmt, kb, caber, gemini, claude, openai, abrirImagem, versao, linhas, pintar, trocarAba, adicionarImagens, soltarArquivos

### meu app modular

**client/public/ferramentas/um-por-um/js/46-molde.js** — 110.2 KB, 4 linhas, 101 funções
- O que faz: "Meu App Modular" — telas/seções: 🧩 Meu App Modular — botões: 📂 Importar · 👁
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: desenhar, desenhar, menu, lerZip, lerLista, s, u, o, h, A, n, s, n, f, s

### meu caminho (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/meu-caminho.html** ⭐ mais completa — 49.0 KB, 474 linhas, 34 funções
- O que faz: "Meu Caminho" — telas/seções: 🗺 Meu roteiro · ' + nome + ' · ✍️ O meu roteiro escrito · 🩺 Consultas · 📌 Próximas — botões: ' + m.icone + ' ' + OF.esc(m.nome) + ' · ' + i + ' · 💾 Guardar o dia · 📋 Copiar a conversa · 📋 Ver outros modelos · 💾 Guardar ⚙️ · ↩️ Voltar ao texto original · 🗑 Apagar esta conversa · ' + x.nome + ' · 🗑
- Usa: 🤖 IA, 📄 PDF, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: pdf.js, JSZip
- Fala com: cvv.org.br, generativelanguage.googleapis.com, api.groq.com, openrouter.ai
- Algumas funções: desligar, rol, desligar, rol, pintar, reg, qualProv, cfg, jeito, promptDe, modelo, explicar, perguntar, lista, status

**client/public/ferramentas/cacabug/ferramentas/meu-caminho.js** — 48.7 KB, 3 linhas, 32 funções
- O que faz: "Meu Caminho" — telas/seções: 🗺 Meu roteiro · ' + nome + ' · ✍️ O meu roteiro escrito · 🩺 Consultas · 📌 Próximas — botões: ' + m.icone + ' ' + OF.esc(m.nome) + ' · ' + i + ' · 💾 Guardar o dia · 📋 Copiar a conversa · 📋 Ver outros modelos · 💾 Guardar ⚙️ · ↩️ Voltar ao texto original · 🗑 Apagar esta conversa · ' + x.nome + ' · 🗑
- Usa: 🤖 IA, 📄 PDF, 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: pdf.js, JSZip
- Fala com: cvv.org.br, generativelanguage.googleapis.com, api.groq.com, openrouter.ai
- Algumas funções: desligar, rol, pintar, reg, qualProv, cfg, jeito, promptDe, modelo, explicar, perguntar, lista, status, pintar, chaveDigitada

### meu chat

**client/public/ferramentas/meu-chat/index.html** — 14.0 KB, 180 linhas, 4 funções
- O que faz: "Meu Chat" — botões: ☰ · 📌 · 🔗 · 🧪 · 💰 · 🧭 · 🧠 · 🔐 · ⚙️ · 📤
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Algumas funções: desligar, rol, desligar, rol
- 🚨 Tem marca da Replit (pode parar fora de lá).
- 📎 Depende de arquivos .js separados (precisa deles junto).

### meu chat aovivo js ao vivo

**client/public/ferramentas/meu-chat/js/13-aovivo.js** — 3.9 KB, 50 linhas, 5 funções
- O que faz: "Meu Chat — 13-aovivo.js · ⚡ AO VIVO (20/11)"
- Usa: ☁️ Banco online
- Algumas funções: pode, mandar, ligar, chegou, parar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### meu chat app js liga tudo quando abre

**client/public/ferramentas/meu-chat/js/99-app.js** — 750 B, 13 linhas, 0 funções
- O que faz: "Meu Chat — 99-app.js: liga tudo quando abre. */"
- Usa: 📲 Instalável (PWA)

### meu chat arquivos js arquivos zip e acentos

**client/public/ferramentas/meu-chat/js/37-arquivos.js** — 9.6 KB, 100 linhas, 12 funções
- O que faz: "Meu Chat — 37-arquivos.js · 📎 ARQUIVOS, 📦 ZIP e 🔤 ACENTOS (17/11)"
- Usa: 🗜 ZIP, 🐙 GitHub
- Bibliotecas: JSZip
- Fala com: github.com, api.github.com, raw.githubusercontent.com
- Algumas funções: lerTexto, textoDoArquivo, tokens, mil, item, abrirZip, abrirRepo, api, raw, janela, conta, pintar

### meu chat backup js backup de tudo conversas memória ajustes e res

**client/public/ferramentas/meu-chat/js/90-backup.js** — 3.2 KB, 44 linhas, 3 funções
- O que faz: "Meu Chat — 90-backup.js: 💾 backup de tudo (conversas + memória + ajustes) e res"
- Usa: 💾 Salva no aparelho
- Algumas funções: gerar, baixar, restaurar

### meu chat banco js onde tudo fica guardado indexeddb do aparelho não som

**client/public/ferramentas/meu-chat/js/10-banco.js** — 1.6 KB, 26 linhas, 3 funções
- O que faz: "Meu Chat — 10-banco.js: onde tudo fica guardado (IndexedDB do aparelho — não som"
- Usa: 💾 Salva no aparelho
- Algumas funções: abrir, req, loja

### meu chat base js peças comuns mc

**client/public/ferramentas/meu-chat/js/00-base.js** — 2.9 KB, 43 linhas, 0 funções
- O que faz: "Meu Chat — 00-base.js: peças comuns (MC). */"
- Usa: 💾 Salva no aparelho

### meu chat chat js a conversa mensagens fotos mandar parar lista de con

**client/public/ferramentas/meu-chat/js/80-chat.js** — 31.2 KB, 333 linhas, 28 funções
- O que faz: "Meu Chat — 80-chat.js: a conversa (mensagens, fotos, mandar, parar, lista de con"
- Usa: 🔎 OCR
- Bibliotecas: Tesseract
- Fala com: cdn.jsdelivr.net
- Algumas funções: nova, abrirConversa, guardar, reduzir, tokFoto, anexar, pintarAnexos, carregar, juntarFotos, ocrFotos, htmlMsg, dedup, hora, pintar, mandar

### meu chat codigos js meus códigos

**client/public/ferramentas/meu-chat/js/38-codigos.js** — 7.4 KB, 73 linhas, 10 funções
- O que faz: "Meu Chat — 38-codigos.js · 🧪 MEUS CÓDIGOS (17/11)"
- Algumas funções: todos, gravar, tituloDe, igual, guardar, pintar, clique, atualizar, abrir, playground
- 🚨 Tem marca da Replit (pode parar fora de lá).

### meu chat cofre js cofre de chaves

**client/public/ferramentas/meu-chat/js/87-cofre.js** — 10.2 KB, 115 linhas, 10 funções
- O que faz: "Meu Chat — 87-cofre.js: 🔐 Cofre de chaves."
- Usa: ☁️ Banco online, 📂 Abre arquivos
- Algumas funções: todas, pintar, guardar, mandarNuvem, status, conteudo, baixar, trazer, selarTexto, trazerTexto

### meu chat config js chaves das ias modelo busca voz instruções tema

**client/public/ferramentas/meu-chat/js/85-config.js** — 16.8 KB, 117 linhas, 6 funções
- O que faz: "Meu Chat — 85-config.js: ⚙️ chaves das IAs, modelo, busca, voz, instruções, tema"
- Usa: 🔊 Fala (TTS)
- Algumas funções: opcoesVoz, pintar, clique, mudou, aplicarTema, abrir

### meu chat contextos js contextos cartões de assunto que você liga e

**client/public/ferramentas/meu-chat/js/33-contextos.js** — 14.3 KB, 178 linhas, 11 funções
- O que faz: "Meu Chat — 33-contextos.js: 📌 CONTEXTOS — "cartões" de assunto que você LIGA e"
- Usa: ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos
- Algumas funções: lista, gravar, semear, esconder, tokens, ligados, texto, pintarChip, pintar, novo, clique
- 🚨 Tem marca da Replit (pode parar fora de lá).

### meu chat docs js documentação dos projetos

**client/public/ferramentas/meu-chat/js/44-docs.js** — 3.2 KB, 35 linhas, 2 funções
- O que faz: "Meu Chat — 44-docs.js · 📄 DOCUMENTAÇÃO DOS PROJETOS (18/11)"
- Algumas funções: ler, abrir

### meu chat entrada js tela de login na entrada

**client/public/ferramentas/meu-chat/js/14-entrada.js** — 11.0 KB, 108 linhas, 7 funções
- O que faz: "Meu Chat — 14-entrada.js · 🔑 TELA DE LOGIN NA ENTRADA (17/11)"
- Usa: ☁️ Banco online, 💾 Salva no aparelho
- Fala com: xxxx.supabase.co
- Algumas funções: conferirEmail, dentro, dentroDeOutroApp, precisa, mostrar, msg, recuperacao
- 🚨 Tem marca da Replit (pode parar fora de lá).

### meu chat gasto js quanto gastou

**client/public/ferramentas/meu-chat/js/36-gasto.js** — 9.3 KB, 107 linhas, 14 funções
- O que faz: "Meu Chat — 36-gasto.js · 💰 QUANTO GASTOU (17/11)"
- Algumas funções: tabela, dolar, geminiPago, preco, custo, mil, reais, texto, dia, registrar, somar, pintar, linhaT, abrir

### meu chat guarda a tela para abrir sem internet a ia continua precisando de in

**client/public/ferramentas/meu-chat/sw.js** — 2.4 KB, 18 linhas, 0 funções
- O que faz: "Meu Chat — guarda a tela para abrir sem internet (a IA continua precisando de in"
- Usa: 🗜 ZIP, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- 🚨 Tem marca da Replit (pode parar fora de lá).

### meu chat internet js pesquisar e ler links

**client/public/ferramentas/meu-chat/js/50-internet.js** — 4.2 KB, 58 linhas, 3 funções
- O que faz: "Meu Chat — 50-internet.js: 🌐 pesquisar e 🔗 ler links."
- Usa: 🌐 Pesquisa na internet
- Fala com: serper.dev, app.tavily.com, api-dashboard.search.brave.com, google.serper.dev, api.tavily.com, api.search.brave.com, r.jina.ai
- Algumas funções: buscar, lerLink, preparar

### meu chat jeito js o jeito de cada ia

**client/public/ferramentas/meu-chat/js/35-jeito.js** — 4.4 KB, 56 linhas, 5 funções
- O que faz: "Meu Chat — 35-jeito.js: 🎭 O JEITO DE CADA IA."
- Usa: 💾 Salva no aparelho
- Algumas funções: geral, deUma, texto, pintar, ok

### meu chat limpo js

**client/public/ferramentas/meu-chat/js/37-limpo.js** — 6.6 KB, 67 linhas, 10 funções
- O que faz: "Meu Chat — 37-limpo.js (05/12)"
- Algumas funções: limpo, terminal, tok, noPC, PAC, embrulhar, folha, pintar, chip, mk

### meu chat links js links e navegador interno

**client/public/ferramentas/meu-chat/js/43-links.js** — 5.8 KB, 75 linhas, 10 funções
- O que faz: "Meu Chat — 43-links.js · 🔗 LINKS E NAVEGADOR INTERNO (18/11)"
- Algumas funções: todos, salvar, normal, pintar, navegador, atual, trazer, guardar, clique, abrir

### meu chat memoria js a memória que vai junto em toda conversa

**client/public/ferramentas/meu-chat/js/30-memoria.js** — 5.5 KB, 77 linhas, 9 funções
- O que faz: "Meu Chat — 30-memoria.js: 🧠 a memória que vai junto em TODA conversa."
- Algumas funções: texto, salvar, lembrar, esquecer, aplicarMarcas, guiaParaPergunta, tamanhoTexto, sistema, abrir

### meu chat mesa js mesa do lado para tela grande computador

**client/public/ferramentas/meu-chat/js/45-mesa.js** — 13.1 KB, 133 linhas, 17 funções
- O que faz: "Meu Chat — 45-mesa.js · 🧰 MESA DO LADO (18/11) — para tela grande (computador,"
- Algumas funções: LARGA, ligada, montar, guardarAtual, trocarAba, aplicar, cheia, alternar, carregarMontadas, abrirMontada, pintarFerr, rodar, receber, pintarLinks, urlBoa
- 🚨 Tem marca da Replit (pode parar fora de lá).

### meu chat online js modo online igual à replit

**client/public/ferramentas/meu-chat/js/11-online.js** — 11.1 KB, 156 linhas, 9 funções
- O que faz: "Meu Chat — 11-online.js · ☁️ MODO ONLINE (IGUAL À REPLIT) (19/11)"
- Usa: ☁️ Banco online, 💾 Salva no aparelho
- Algumas funções: temFotos, semFotos, ligado, guardarSemInternet, subirPendentes, liberar, ocupa, codsDaNuvem, enxugar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### meu chat previa js ver o código funcionando na hora

**client/public/ferramentas/meu-chat/js/60-previa.js** — 8.1 KB, 88 linhas, 8 funções
- O que faz: "Meu Chat — 60-previa.js: 👁 ver o código funcionando, na hora."
- Bibliotecas: React, Tailwind
- Fala com: unpkg.com, cdn.tailwindcss.com
- Algumas funções: m, paginaHTML, paginaReact, falha, req, App, tipoDe, abrir

### meu chat pronto js aviso de resposta pronta

**client/public/ferramentas/meu-chat/js/41-pronto.js** — 4.0 KB, 57 linhas, 6 funções
- O que faz: "Meu Chat — 41-pronto.js · 🔔 AVISO DE "RESPOSTA PRONTA" (18/11)"
- Usa: 📲 Instalável (PWA)
- Algumas funções: ligado, telaAcesa, pedirPermissao, apito, comecou, terminou

### meu chat provedores js conversar com as ias gemini groq openrouter ope

**client/public/ferramentas/meu-chat/js/20-provedores.js** — 22.1 KB, 290 linhas, 21 funções
- O que faz: "Meu Chat — 20-provedores.js: conversar com as IAs (Gemini, Groq, OpenRouter, Ope"
- Usa: 🤖 IA
- Fala com: generativelanguage.googleapis.com, aistudio.google.com, api.groq.com, console.groq.com, openrouter.ai, api.deepseek.com, platform.deepseek.com, api.openai.com, platform.openai.com, ollama.com, api.perplexity.ai, www.perplexity.ai, openapi.monica.im, platform.monica.im, api.anthropic.com, console.anthropic.com, corsproxy.io, meuchat.local
- Algumas funções: detectar, procurarOllama, chaves, salvarChaves, pontoGemini, listarModelos, pontoLivre, geracao, modeloDe, modelosMonica, testarChave, erroLegivel, buscarIA, corsAviso, ehLimite

### meu chat qr js ler qr code

**client/public/ferramentas/meu-chat/js/39-qr.js** — 5.0 KB, 69 linhas, 8 funções
- O que faz: "Meu Chat — 39-qr.js · 🔳 LER QR CODE (17/11)"
- Usa: 🗜 ZIP, 📂 Abre arquivos, 📷 Câmera
- Fala com: cdn.jsdelivr.net
- Algumas funções: carregar, descompactar, detector, parar, entregar, juntar, abrir, laco

### meu chat restaurar js restaurar qualquer backup

**client/public/ferramentas/meu-chat/js/91-restaurar.js** — 4.7 KB, 53 linhas, 4 funções
- O que faz: "Meu Chat — 91-restaurar.js · ♻️ RESTAURAR QUALQUER BACKUP (18/11)"
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: ler, trazerMeuChat, janela, abrirArquivo

### meu chat testar js testar o código aqui dentro a sandbox

**client/public/ferramentas/meu-chat/js/42-testar.js** — 5.3 KB, 75 linhas, 9 funções
- O que faz: "Meu Chat — 42-testar.js · 🧪 TESTAR O CÓDIGO AQUI DENTRO (a "sandbox") (18/11)"
- Fala com: cdn.jsdelivr.net
- Algumas funções: ehJS, ehPy, podeTestar, trabalhadorJS, fmt, trabalhadorPy, rodar, testar, vai

### meu chat texto js mostra a resposta da ia bonitinha negrito listas link

**client/public/ferramentas/meu-chat/js/70-texto.js** — 7.5 KB, 99 linhas, 6 funções
- O que faz: "Meu Chat — 70-texto.js: mostra a resposta da IA bonitinha (negrito, listas, link"
- Algumas funções: inline, adivinhar, linguagem, separarBlocos, render, ligar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### meu chat ver nuvem js ver a nuvem

**client/public/ferramentas/meu-chat/js/16-ver-nuvem.js** — 7.6 KB, 76 linhas, 6 funções
- O que faz: "Meu Chat — 16-ver-nuvem.js · 📊 VER A NUVEM (20/11)"
- Usa: ☁️ Banco online
- Algumas funções: nomeTipo, data, abrir, resumo, linhas, clique

### meu chat voz conversa js liga o conversar por voz sk voz no

**client/public/ferramentas/meu-chat/js/38-voz-conversa.js** — 1.5 KB, 26 linhas, 1 funções
- O que faz: "Meu Chat — 38-voz-conversa.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) no �"
- Algumas funções: atualizar

### meu chat voz js falar ditado e ouvir a resposta

**client/public/ferramentas/meu-chat/js/40-voz.js** — 15.8 KB, 227 linhas, 32 funções
- O que faz: "Meu Chat — 40-voz.js: 🎤 falar (ditado) e 🔊 ouvir a resposta."
- Usa: 🔊 Fala (TTS), 🎤 Ditado
- Algumas funções: podeOuvir, ouvir, parar, marcar, paraFala, pedacos, noPC, motor, temAndroid, temNavegador, natural, vozesAparelho, cfgVoz, falarFrase, enfileirar

### meu projeto (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/meu-projeto.html** ⭐ mais completa — 27.0 KB, 253 linhas, 38 funções
- O que faz: "🚀 Meu Projeto" — telas/seções: 🚀 Meu Projeto · Como funciona · 🪟 Windows — setup.ps1 (PowerShell) · 🐧 Termux (celular) / Mac / Linux — setup.sh · Bem-vindo! — botões: ➕ Novo · 📥 Importar ZIP/arquivos · ✏️ · 🗑 · 📁 Arquivos · 🪟🐧 Levar para o PC / Termux · 📊 Resumo · 📄 Arquivo · 📁 Pasta · 🗜 Baixar ZIP
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Algumas funções: desligar, rol, desligar, rol, $, E, aviso, baixar, copiar, abrirDB, tx, todos, gravar, tirar, MODELO
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/mini-sk/js/99-app.js** — 28.5 KB, 390 linhas, 23 funções
- O que faz: "Meu projeto"
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Algumas funções: fs, mobile, setTree, openSide, closeSide, toggleSide, starterFiles, kvTudo, backupTudo, textoDosArquivos, juntarListas, assinatura, restaurarTudo, buildProjects, $

### meus links

**client/public/ferramentas/mini-sk/js/87-links.js** — 15.4 KB, 210 linhas, 19 funções
- O que faz: "Meus Links"
- Usa: 📂 Abre arquivos
- Algumas funções: fs, salvarLocal, salvar, carregar, sincNuvem, icone, nomeDe, extrair, build, $, juntar, adicionar, render, onListClick, paginaHTML

### middleware requer jwt válido popula req user

**server/middleware/jwt-auth.ts** — 2.0 KB, 64 linhas, 7 funções
- O que faz: "Middleware: requer JWT válido. Popula req.user */"
- Algumas funções: getJwtSecret, signToken, verifyToken, extractToken, requireJwt, optionalJwt, requireAdmin
- 🔑 Tem chave ou senha ESCRITA no código — troque a chave e tire do arquivo antes de publicar.

### minhas ias uma lista de chaves com o nome que você der ollama clau

**client/src/components/minhas-ias.tsx** — 5.0 KB, 75 linhas, 9 funções
- O que faz: "🧠 Minhas IAs (24/12): uma LISTA de chaves com o nome que você der (Ollama, Clau"
- Usa: 💾 Salva no aparelho
- Algumas funções: lerIAs, gravarIAs, iaAtivaNome, usarIA, mascarar, MinhasIAsDialog, salvar, aoColarChave, guardar

### mini sk 81b pronto js aviso de pronto

**client/public/ferramentas/mini-sk/js/81b-pronto.js** — 4.3 KB, 57 linhas, 6 funções
- O que faz: "Mini SK — 81b-pronto.js · 🔔 AVISO DE "PRONTO" (18/11)"
- Usa: 📲 Instalável (PWA)
- Algumas funções: ligado, apito, avisar, pedir, botoes, mk

### mini sk 81c saldo voz js

**client/public/ferramentas/mini-sk/js/81c-saldo-voz.js** — 3.4 KB, 50 linhas, 4 funções
- O que faz: "Mini SK — 81c-saldo-voz.js (05/12)"
- Algumas funções: prov, chaveAtiva, chip, tok

### mini sk 86i comandos cb js os botões do caça bug dentro do mini sk

**client/public/ferramentas/mini-sk/js/86i-comandos-cb.js** — 7.4 KB, 76 linhas, 6 funções
- O que faz: "Mini SK — 86i-comandos-cb.js · ⚡ OS BOTÕES DO CAÇA-BUG DENTRO DO MINI SK (20/11)"
- Algumas funções: CD, E, mandar, planoPublicar, publicar, botoes
- 🚨 Tem marca da Replit (pode parar fora de lá).

### mini sk 87b esquema js esquema do projeto tecnologias

**client/public/ferramentas/mini-sk/js/87b-esquema.js** — 15.6 KB, 164 linhas, 14 funções
- O que faz: "Mini SK — 87b-esquema.js · 📐 ESQUEMA DO PROJETO + 🏷 TECNOLOGIAS (20/11)"
- Usa: 📄 PDF, 📝 Word, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho
- Bibliotecas: pdf.js, JSZip, mammoth, Tailwind, Supabase
- Algumas funções: tecnologias, tem, blocoEntre, partirTopo, drizzle, prisma, sqlArquivos, lerEsquema, nomeDe, q, deps, visita, resumoParaIA, abrir
- 🚨 Tem marca da Replit (pode parar fora de lá).

### mini sk 87c ferramentas js ferramentas sem ia

**client/public/ferramentas/mini-sk/js/87c-ferramentas.js** — 7.4 KB, 38 linhas, 3 funções
- O que faz: "Mini SK — 87c-ferramentas.js · 🧰 FERRAMENTAS SEM IA (20/11)"
- Usa: 🗜 ZIP
- Algumas funções: mandar, abrirUma, abrir
- 🚨 Tem marca da Replit (pode parar fora de lá).

### mini sk 87d ferr projeto js ferramentas que usam o projeto aberto

**client/public/ferramentas/mini-sk/js/87d-ferr-projeto.js** — 7.1 KB, 87 linhas, 7 funções
- O que faz: "Mini SK — 87d-ferr-projeto.js · 🆕 FERRAMENTAS QUE USAM O PROJETO ABERTO (30/11)"
- Usa: 🗜 ZIP
- Algumas funções: mandarParaIA, abrir, fechar, projetoComoArquivo, espera, usarAberto, faixa
- 🚨 Tem marca da Replit (pode parar fora de lá).

### mini sk 87f cofre gh js cofre em js o mesmo do faxina sk chaves tranca

**client/public/ferramentas/mini-sk/js/87f-cofre-gh.js** — 10.0 KB, 101 linhas, 16 funções
- O que faz: "Mini SK — 87f-cofre-gh.js · 🔐 COFRE em JS (o mesmo do Faxina SK): chaves tranca"
- Usa: 🐙 GitHub, 💾 Salva no aparelho
- Fala com: api.github.com, github.com
- Algumas funções: $, esc, ler, gravar, status, gh, derivar, b64, deB64, trancar, abrirTranca, carregar, salvar, telaEntrar, entrar

### mini sk js

**client/public/ferramentas/mini-sk/index.html** — 17.9 KB, 197 linhas, 2 funções
- O que faz: "Mini SK JS" — botões: ☰ · Mini SK · ◀ · 🔐 Cofre · 🧰 Tudo · 🔍 Buscar · 🤖 IA · ⌨️ Terminal · ⚡ Node · 📱 Termux
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📲 Instalável (PWA)
- Bibliotecas: JSZip, highlight.js
- Algumas funções: desligar, rol
- 🚨 Tem marca da Replit (pode parar fora de lá).
- 📎 Depende de arquivos .js separados (precisa deles junto).

### mini sk service worker

**client/public/ferramentas/mini-sk/sw.js** — 2.3 KB, 47 linhas, 1 funções
- O que faz: "Mini SK — service worker"
- Algumas funções: comLacre

### modo econômico ai studio (2 versões)

**client/public/ferramentas/ai-studio/js/economico.js** ⭐ mais completa — 6.0 KB, 76 linhas, 6 funções
- O que faz: "💰 Modo econômico — AI Studio (04/12)"
- Usa: 💾 Salva no aparelho
- Algumas funções: limpo, aplicar, esc, tok, mostrar, botao

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/economico.js** — 6.0 KB, 76 linhas, 6 funções
- O que faz: "💰 Modo econômico — AI Studio (04/12)"
- Usa: 💾 Salva no aparelho
- Algumas funções: limpo, aplicar, esc, tok, mostrar, botao

### modo juridico (2 versões)

**client/public/ferramentas/ai-studio/js/modo-juridico.js** ⭐ mais completa — 30.3 KB, 277 linhas, 37 funções
- O que faz: "========================================================================="
- Usa: 📝 Word, 🗜 ZIP, 🔎 OCR, 🐙 GitHub, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: pdf.js, JSZip, Tesseract
- Fala com: cdn.jsdelivr.net, api.github.com, github.com
- Algumas funções: $id, E, toast, pausa, pdf, lerArquivo, semTexto, ocrPaginas, tokenGH, gh, doRepositorio, temT, noPC, ehCel, ondeT

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/modo-juridico.js** — 30.3 KB, 277 linhas, 37 funções
- O que faz: "========================================================================="
- Usa: 📝 Word, 🗜 ZIP, 🔎 OCR, 🐙 GitHub, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: pdf.js, JSZip, Tesseract
- Fala com: cdn.jsdelivr.net, api.github.com, github.com
- Algumas funções: $id, E, toast, pausa, pdf, lerArquivo, semTexto, ocrPaginas, tokenGH, gh, doRepositorio, temT, noPC, ehCel, ondeT

### monta projeto (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/monta-projeto.html** ⭐ mais completa — 28.3 KB, 343 linhas, 29 funções
- O que faz: "Monta Projeto" — telas/seções: 🧩 Monta Projeto · 1. Entrada · 2. Arquivos achados · 3. Relatório · 🧵 Juntar em 1 página (a ordem importa) — botões: 🔍 Achar os arquivos no texto · 📂 Arquivos / .zip / conversa (.md .txt) · 👁 Prévia juntada · ⬇ Baixar a página juntada · 📦 Baixar projeto (.zip) · 📄 Baixar como 1 arquivo .html · 👁 Prévia da página principal · 📤 Enviar (Drive, WhatsApp…) · 👁 Ver · ▶ Abrir
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: cdnjs.cloudflare.com
- Algumas funções: desligar, rol, desligar, rol, $, esc, limpa, ehTexto, por, extrair, atual, pintar, mover, renomear, principal

**client/public/ferramentas/cacabug/ferramentas/monta-projeto.js** — 27.0 KB, 3 linhas, 25 funções
- O que faz: "Monta Projeto" — telas/seções: 🧩 Monta Projeto · 1. Entrada · 2. Arquivos achados · 3. Relatório · 🧵 Juntar em 1 página (a ordem importa) — botões: 🔍 Achar os arquivos no texto · 📂 Arquivos / .zip / conversa (.md .txt) · 👁 Prévia juntada · ⬇ Baixar a página juntada · 📦 Baixar projeto (.zip) · 📄 Baixar como 1 arquivo .html · 👁 Prévia da página principal · 📤 Enviar (Drive, WhatsApp…) · 👁 Ver · ▶ Abrir
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: $, esc, limpa, ehTexto, por, extrair, atual, pintar, mover, renomear, principal, resolver, refsDe, relatorio, b64

### montador de padrões

**client/public/ferramentas/mini-juridico/ferramentas/montador-padroes.html** — 24.9 KB, 238 linhas, 29 funções
- O que faz: "Montador de Padrões" — telas/seções: 🧩 Montador de Padrões · 1 O arquivo · 2 Os padrões que eu achei · 3 Diga o que é cada pedaço · 4 O resultado — botões: Ver exemplo · ⬇ Baixar · 📋 Copiar · ➡ Mandar ao ⚡ Processar · 💾 Salvar como modelo · ⬇ Exportar modelos · ✅ Usar no texto acima · 🗑 Apagar
- Usa: 📄 PDF, 🧮 Cálculo judicial, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: pdf.js
- Fala com: cdnjs.cloudflare.com, cdn.jsdelivr.net
- Algumas funções: desligar, rol, desligar, rol, $, esc, tipo, pedacos, forma, semTexto, analisar, sugerir, escolher, pintarCols, normal

### montador de receita

**client/public/ferramentas/montador-receita.html** — 266.6 KB, 136 linhas, 139 funções
- O que faz: "🧾 Montador de Receita" — telas/seções: 🧾 Montador de Receita · 1. Importar · 2. A receita (confira e mude o que quiser) · 3. Montar — botões: 🧩 Montar agora (app pronto .zip) · 👁 Ver o app antes de baixar · ⬇ Só a receita (receita.json) · ⬇ montar.py
- Usa: 📝 Word, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: desligar, rol, s, u, o, h, A, n, s, n, f, s, n, s, h
- 📎 Depende de arquivos .js separados (precisa deles junto).

### montador html

**client/public/ferramentas/mini-juridico/js/lib/ferr/montador_html.js** — 180.9 KB, 3 linhas, 140 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 📄 PDF, 📝 Word, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: pdf.js, JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, cdnjs.cloudflare.com, cdn.jsdelivr.net
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

### montador padroes html

**client/public/ferramentas/mini-juridico/js/lib/ferr/montador-padroes_html.js** — 22.7 KB, 3 linhas, 25 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 📄 PDF, 🧮 Cálculo judicial, 💾 Salva no aparelho
- Bibliotecas: pdf.js
- Fala com: cdnjs.cloudflare.com, cdn.jsdelivr.net
- Algumas funções: $, esc, tipo, pedacos, forma, semTexto, analisar, sugerir, escolher, pintarCols, normal, linhasDoPadrao, montar, fmt, num

### montador sk (2 versões)

**client/public/ferramentas/montador-sk.html** ⭐ mais completa — 133.8 KB, 347 linhas, 146 funções
- O que faz: "Montador SK" — botões: ↩ Voltar atrás · 1 📂 Abrir · 2 🔎 Relatório · 3 🧪 Testar · 4 🧩 Montar · 5 ⬇ Baixar · ⬇ Baixar relatório · Como está · 1️⃣ Tirar as travas · 2️⃣ Tirar travas + casca do Caça-Bug
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: desligar, rol, solto, s, u, o, h, A, n, s, n, f, s, n, s
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/cacabug/ferramentas/montador.js** — 135.1 KB, 3 linhas, 144 funções
- O que faz: "Montador SK" — botões: ↩ Voltar atrás · 1 📂 Abrir · 2 🔎 Relatório · 3 🧪 Testar · 4 🧩 Montar · 5 ⬇ Baixar · ⬇ Baixar relatório · Como está · 1️⃣ Tirar as travas · 2️⃣ Tirar travas + casca do Caça-Bug
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: solto, s, u, o, h, A, n, s, n, f, s, n, s, h, i

### montador universal (5 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/montador-universal.html** ⭐ mais completa — 179.8 KB, 1013 linhas, 144 funções
- O que faz: "Montador Universal" — telas/seções: 🧩 Montador Universal · 1. Arquivo · Regras do modelo · Converter para · 📚 Modelos — botões: 📂 Abrir qualquer arquivo · ✍️ Colar texto · 📁 Itens · 🔢 Linhas · 👁 Original · 🧩 Regras · ✅ Resultado · ⤓ Converter e baixar · 📚 Modelos · ☑ Todos
- Usa: 📄 PDF, 📝 Word, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: pdf.js, JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, cdnjs.cloudflare.com, cdn.jsdelivr.net
- Algumas funções: desligar, rol, desligar, rol, s, u, o, h, A, n, s, n, f, s, n

**client/public/ferramentas/mini-juridico/ferramentas/montador.html** — 179.8 KB, 1013 linhas, 144 funções
- O que faz: "Montador Universal" — telas/seções: 🧩 Montador Universal · 1. Arquivo · Regras do modelo · Converter para · 📚 Modelos — botões: 📂 Abrir qualquer arquivo · ✍️ Colar texto · 📁 Itens · 🔢 Linhas · 👁 Original · 🧩 Regras · ✅ Resultado · ⤓ Converter e baixar · 📚 Modelos · ☑ Todos
- Usa: 📄 PDF, 📝 Word, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: pdf.js, JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, cdnjs.cloudflare.com, cdn.jsdelivr.net
- Algumas funções: desligar, rol, desligar, rol, s, u, o, h, A, n, s, n, f, s, n

**client/public/ferramentas/montador-universal.html** — 179.8 KB, 1013 linhas, 144 funções
- O que faz: "Montador Universal" — telas/seções: 🧩 Montador Universal · 1. Arquivo · Regras do modelo · Converter para · 📚 Modelos — botões: 📂 Abrir qualquer arquivo · ✍️ Colar texto · 📁 Itens · 🔢 Linhas · 👁 Original · 🧩 Regras · ✅ Resultado · ⤓ Converter e baixar · 📚 Modelos · ☑ Todos
- Usa: 📄 PDF, 📝 Word, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: pdf.js, JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, cdnjs.cloudflare.com, cdn.jsdelivr.net
- Algumas funções: desligar, rol, desligar, rol, s, u, o, h, A, n, s, n, f, s, n

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/montador.html** — 173.9 KB, 955 linhas, 137 funções
- O que faz: "Montador Universal" — telas/seções: 🧩 Montador Universal · 1. Arquivo · Regras do modelo · Converter para · 📚 Modelos — botões: 📂 Abrir qualquer arquivo · ✍️ Colar texto · 📁 Itens · 🔢 Linhas · 👁 Original · 🧩 Regras · ✅ Resultado · ⤓ Converter e baixar · 📚 Modelos · ☑ Todos
- Usa: 📄 PDF, 📝 Word, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: pdf.js, JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, cdnjs.cloudflare.com, cdn.jsdelivr.net
- Algumas funções: desligar, rol, desligar, rol, s, u, o, h, A, n, s, n, f, s, n

**client/public/ferramentas/cacabug/ferramentas/montador-universal.js** — 182.2 KB, 3 linhas, 142 funções
- O que faz: "Montador Universal" — telas/seções: 🧩 Montador Universal · 1. Arquivo · Regras do modelo · Converter para · 📚 Modelos — botões: 📂 Abrir qualquer arquivo · ✍️ Colar texto · 📁 Itens · 🔢 Linhas · 👁 Original · 🧩 Regras · ✅ Resultado · ⤓ Converter e baixar · 📚 Modelos · ☑ Todos
- Usa: 📄 PDF, 📝 Word, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: pdf.js, JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, cdnjs.cloudflare.com, cdn.jsdelivr.net
- Algumas funções: desligar, rol, s, u, o, h, A, n, s, n, f, s, n, s, h

### motor

**client/public/ferramentas/mini-juridico/js/21-motor.js** — 10.9 KB, 72 linhas, 3 funções
- O que faz: "========================================================================="
- Algumas funções: editado, atual, montar

### nacl fast min

**client/public/ferramentas/mini-sk/js/lib/nacl-fast.min.js** — 31.9 KB, 2 linhas, 52 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Fala com: github.com
- Algumas funções: t, n, e, o, i, h, a, f, s, c, u, y, l, w, p

### navegador de verdade abre qualquer site sem sair do mini sk youtube githu

**client/public/ferramentas/mini-sk/js/86h-navegador.js** — 2.3 KB, 48 linhas, 8 funções
- O que faz: "🌐 Navegador de verdade — abre QUALQUER site sem sair do Mini SK (YouTube, GitHu"
- Usa: 🌐 Pesquisa na internet
- Fala com: duckduckgo.com
- Algumas funções: A, P, temDeVerdade, arrumar, guardar, abrir, perguntar, ligar

### navegador mini sk

**client/public/ferramentas/mini-sk/js/96d-exe-minisk.js** — 76.6 KB, 27 linhas, 86 funções
- O que faz: "🌐 Navegador — Mini SK"
- Usa: 🔊 Fala (TTS), 🗜 ZIP, 🌐 Pesquisa na internet, 💾 Salva no aparelho
- Fala com: duckduckgo.com
- Algumas funções: desligarPlaca, log, portaOcupada, portaLivre, rodarSaida, donoDaPorta, servirApp, ligarTudo, pedir, ollamaLigado, ligarOllama, abrirNavegador, ir, lerJanela, guardarJanela

### navegador sk (3 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/navegador-sk/index.html** ⭐ mais completa — 5.9 KB, 73 linhas, 4 funções
- O que faz: "Navegador SK" — telas/seções: 🌐 Navegador SK — botões: ← · → · Ir · ⋮ · 🌐 Página · 📖 Leitura · ✖ · ⭐ Salvar nos favoritos · 📌 Guardar esta página no aparelho · 🗂️ Páginas guardadas
- Usa: 💾 Salva no aparelho, 📲 Instalável (PWA)
- Algumas funções: desligar, rol, desligar, rol
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/index.html** — 5.9 KB, 73 linhas, 4 funções
- O que faz: "Navegador SK" — telas/seções: 🌐 Navegador SK — botões: ← · → · Ir · ⋮ · 🌐 Página · 📖 Leitura · ✖ · ⭐ Salvar nos favoritos · 📌 Guardar esta página no aparelho · 🗂️ Páginas guardadas
- Usa: 💾 Salva no aparelho, 📲 Instalável (PWA)
- Algumas funções: desligar, rol, desligar, rol
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/mini-juridico/js/lib/ferr/navegador-sk.js** — 33.0 KB, 3 linhas, 20 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: ⚖️ DJEN/CNJ/tribunal, 🌐 Pesquisa na internet, 💾 Salva no aparelho, 📲 Instalável (PWA)
- Fala com: api.allorigins.win, corsproxy.io, api.codetabs.com, r.jina.ai, html.duckduckgo.com, translate.googleapis.com, www.tjmg.jus.br, www.stj.jus.br, portal.stf.jus.br, portal.trt3.jus.br, www.gov.br, www.planalto.gov.br, www.jusbrasil.com.br, pt.wikipedia.org
- Algumas funções: db, op, comTempo, pareceHtml, lerTexto, tradTexto, limpa, ir, modo, traduzir, linkReal, montarPagina, montarLeitura, mostrar, favs

### navegador sk base js peças comuns (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/navegador-sk/js/00-base.js** ⭐ mais completa — 2.5 KB, 39 linhas, 2 funções
- O que faz: "Navegador SK — 00-base.js: peças comuns. */"
- Usa: 💾 Salva no aparelho
- Algumas funções: db, op

**client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/00-base.js** — 2.5 KB, 39 linhas, 2 funções
- O que faz: "Navegador SK — 00-base.js: peças comuns. */"
- Usa: 💾 Salva no aparelho
- Algumas funções: db, op

### navegador sk busca js busca o site (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/navegador-sk/js/10-busca.js** ⭐ mais completa — 4.0 KB, 69 linhas, 3 funções
- O que faz: "Navegador SK — 10-busca.js: busca o site."
- Usa: 🌐 Pesquisa na internet
- Fala com: api.allorigins.win, corsproxy.io, api.codetabs.com, r.jina.ai, html.duckduckgo.com
- Algumas funções: comTempo, pareceHtml, lerTexto

**client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/10-busca.js** — 4.0 KB, 69 linhas, 3 funções
- O que faz: "Navegador SK — 10-busca.js: busca o site."
- Usa: 🌐 Pesquisa na internet
- Fala com: api.allorigins.win, corsproxy.io, api.codetabs.com, r.jina.ai, html.duckduckgo.com
- Algumas funções: comTempo, pareceHtml, lerTexto

### navegador sk inicio js liga os botões e reabre a última página sem sumir (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/navegador-sk/js/90-inicio.js** ⭐ mais completa — 1.6 KB, 22 linhas, 1 funções
- O que faz: "Navegador SK — 90-inicio.js: liga os botões e reabre a última página (sem sumir"
- Usa: 📲 Instalável (PWA)
- Algumas funções: pintarModo

**client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/90-inicio.js** — 1.6 KB, 22 linhas, 1 funções
- O que faz: "Navegador SK — 90-inicio.js: liga os botões e reabre a última página (sem sumir"
- Usa: 📲 Instalável (PWA)
- Algumas funções: pintarModo

### navegador sk leitura js tira só o texto principal da página modo leitura (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/navegador-sk/js/30-leitura.js** ⭐ mais completa — 2.2 KB, 35 linhas, 1 funções
- O que faz: "Navegador SK — 30-leitura.js: tira só o texto principal da página (modo leitura)"
- Algumas funções: limpa

**client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/30-leitura.js** — 2.2 KB, 35 linhas, 1 funções
- O que faz: "Navegador SK — 30-leitura.js: tira só o texto principal da página (modo leitura)"
- Algumas funções: limpa

### navegador sk pagina js mostra o site aqui dentro página ou só o texto (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/navegador-sk/js/40-pagina.js** ⭐ mais completa — 6.4 KB, 120 linhas, 7 funções
- O que faz: "Navegador SK — 40-pagina.js: mostra o site aqui dentro (🌐 Página) ou só o texto"
- Usa: 🌐 Pesquisa na internet
- Algumas funções: ir, modo, traduzir, linkReal, montarPagina, montarLeitura, mostrar

**client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/40-pagina.js** — 6.4 KB, 120 linhas, 7 funções
- O que faz: "Navegador SK — 40-pagina.js: mostra o site aqui dentro (🌐 Página) ou só o texto"
- Usa: 🌐 Pesquisa na internet
- Algumas funções: ir, modo, traduzir, linkReal, montarPagina, montarLeitura, mostrar

### navegador sk traducao js traduz para o português de graça tradutor do go (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/navegador-sk/js/20-traducao.js** ⭐ mais completa — 2.5 KB, 47 linhas, 1 funções
- O que faz: "Navegador SK — 20-traducao.js: traduz para o português, de graça (tradutor do Go"
- Fala com: translate.googleapis.com
- Algumas funções: tradTexto

**client/public/ferramentas/mini-juridico/ferramentas/navegador-sk/js/20-traducao.js** — 2.5 KB, 47 linhas, 1 funções
- O que faz: "Navegador SK — 20-traducao.js: traduz para o português, de graça (tradutor do Go"
- Fala com: translate.googleapis.com
- Algumas funções: tradTexto

### navigation menu

**client/src/components/ui/navigation-menu.tsx** — 5.0 KB, 129 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### nome

**client/public/ferramentas/mini-sk/js/98l-juntar.js** — 14.7 KB, 145 linhas, 7 funções
- O que faz: "' + nome + '"
- Usa: 🗜 ZIP, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: cdnjs.cloudflare.com
- Algumas funções: slug, INDEX, converter, telaJS, fichasDisponiveis, juntar, ligar

### nomes dos modelos de ia num lugar só

**shared/modelos-ia.ts** — 2.8 KB, 39 linhas, 1 funções
- O que faz: "🤖 Nomes dos modelos de IA num lugar só (15/11)."
- Usa: 🤖 IA
- Fala com: api.anthropic.com, openrouter.ai, api.openai.com, api.groq.com, api.perplexity.ai, generativelanguage.googleapis.com, api.x.ai
- Algumas funções: detectarChave

### not found

**client/src/pages/not-found.tsx** — 1.1 KB, 33 linhas, 1 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: NotFound

### novo

**client/public/ferramentas/mini-sk/js/50-tree.js** — 13.0 KB, 240 linhas, 22 funções
- O que faz: "Novo"
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Algumas funções: fs, build, render, walk, targetDir, onClick, toolbar, newFile, newDir, starter, expandTo, rename, moveAsk, move, remove
- 🚨 Tem marca da Replit (pode parar fora de lá).

### npm run dev liga o sk jurídico inteiro com um comando

**iniciar.mjs** — 2.2 KB, 32 linhas, 4 funções
- O que faz: "⚖️ npm run dev — liga o SK Jurídico inteiro com UM comando:"
- Algumas funções: ligar, escrever, responde, parar

### numerador de códigos

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/numerador.html** — 144.4 KB, 244 linhas, 118 funções
- O que faz: "Numerador de Códigos" — telas/seções: 🔢 Numerador de Códigos — botões: 📂 Importar códigos (HTML ou .zip) · ⬇ Baixar tudo numerado (.zip) · 📤 Enviar (Arquivos, Drive, WhatsApp…) · 🧹 Começar de novo · ✕ Fechar · 👁
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: desligar, rol, desligar, rol, s, u, o, h, A, n, s, n, f, s, n

### nuvem (2 versões)

**client/public/ferramentas/meu-chat/js/12-nuvem.js** ⭐ mais completa — 38.5 KB, 440 linhas, 48 funções
- O que faz: "========================================================================="
- Usa: ☁️ Banco online, 💾 Salva no aparelho
- Fala com: supabase.com, xxxx.supabase.co
- Algumas funções: temEmb, secreta, cfg, salvarConfig, sessao, ehNeon, neonConn, logado, ligada, auth, traduzir, guardarSessao, token, tabDe, tipoDe
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/mini-juridico/js/13-nuvem.js** — 32.7 KB, 393 linhas, 48 funções
- O que faz: "========================================================================="
- Usa: ☁️ Banco online, 💾 Salva no aparelho
- Fala com: supabase.com, console.neon.tech, xxxx.supabase.co
- Algumas funções: MCK, lerMC, gravarMC, SQL_TABELAS, sqlCerto, temEmb, secreta, cfg, sessao, tipoNuvem, neonConn, ehNeon, logado, ligada, traduzir
- 🚨 Tem marca da Replit (pode parar fora de lá).

### nuvem j backup de tudo github

**client/public/ferramentas/um-por-um/js/47-nuvem.js** — 19.4 KB, 125 linhas, 29 funções
- O que faz: "47-nuvem (22/12-J) · ☁️ BACKUP DE TUDO + GITHUB"
- Usa: 🐙 GitHub, 💾 Salva no aparelho, 📂 Abre arquivos
- Fala com: api.github.com
- Algumas funções: ghTok, repoBk, b64, deb64, juntar, segredosAtuais, chaveDaSenha, paraB64, trancar, destrancar, aplicarSegredos, aplicar, baixar, gh, lerConteudo

### nuvem pelo neon usada pelo meu chat e pelo sk jurídico html (2 versões)

**client/public/ferramentas/meu-chat/js/lib/nuvem-neon.js** ⭐ mais completa — 5.4 KB, 75 linhas, 7 funções
- O que faz: "🐘 Nuvem pelo NEON (17/11) — usada pelo Meu Chat e pelo SK Jurídico HTML."
- Usa: ☁️ Banco online
- Fala com: cdn.jsdelivr.net
- Algumas funções: q, traduzir, preparar, upsert, listar, conv, consulta

**client/public/ferramentas/mini-juridico/js/lib/nuvem-neon.js** — 5.4 KB, 75 linhas, 7 funções
- O que faz: "🐘 Nuvem pelo NEON (17/11) — usada pelo Meu Chat e pelo SK Jurídico HTML."
- Usa: ☁️ Banco online
- Fala com: cdn.jsdelivr.net
- Algumas funções: q, traduzir, preparar, upsert, listar, conv, consulta

### o endereço colado em configurações config local json só entra no amb

**server/storage.ts** — 18.9 KB, 282 linhas, 3 funções
- O que faz: "🔧 28/10: o endereço colado em Configurações (config.local.json) só entra no amb"
- Algumas funções: reconnectDb, uid, checkDbAndInitStorage

### o motor js app js do app juntado

**client/public/ferramentas/mini-sk/js/lib/junto-app-src.js** — 7.6 KB, 3 linhas, 12 funções
- O que faz: "o motor (js/app.js) do 🧱 app juntado */"
- Usa: 💾 Salva no aparelho
- Algumas funções: $, esc, lerPref, pref, carregarLib, documentoDa, janelaDa, montar, abrir, visiveis, lista, iniciar

### o texto do sk banco js para pôr nos apps do playground e nos projetos

**client/public/ferramentas/mini-sk/js/lib/sk-banco-src.js** — 9.2 KB, 3 linhas, 10 funções
- O que faz: "o texto do sk-banco.js, para pôr nos apps do Playground e nos projetos */"
- Usa: 💾 Salva no aparelho
- Algumas funções: uid, abrirIDB, op, p, ponte, chamar, abrir, tabela, b64, chave

### ollama ia grátis no próprio computador ou no termux do celular sem chave

**client/src/components/ollama-card.tsx** — 6.9 KB, 127 linhas, 7 funções
- O que faz: "🦙 Ollama — IA grátis no próprio computador (ou no Termux do celular), sem chave"
- Usa: 💾 Salva no aparelho
- Fala com: ollama.com
- Algumas funções: chamar, OllamaCard, ver, ligar, baixar, usar, voltarGemini

### ollama ia grátis rodando no próprio computador ou no termux do celular

**server/routes/ollama.ts** — 3.7 KB, 83 linhas, 2 funções
- O que faz: "🦙 Ollama — IA grátis rodando no PRÓPRIO computador (ou no Termux do celular)."
- Algumas funções: comTempo, status

### ollama sk jurídico

**client/public/ollama.html** — 9.2 KB, 123 linhas, 7 funções
- O que faz: "🦙 Ollama — SK Jurídico" — telas/seções: 🦙 Ollama — IA grátis no seu aparelho — botões: 🔄 Verificar · 🦙 Ligar o Ollama · ✅ Usar o Ollama no jurídico · ↩ Voltar para o Gemini · ⬇
- Usa: 💾 Salva no aparelho, 📲 Instalável (PWA)
- Fala com: ollama.com
- Algumas funções: desligar, rol, chamar, emUso, pintar, ocupado, ver
- 📎 Depende de arquivos .js separados (precisa deles junto).

### organizador

**client/public/ferramentas/mini-sk/js/lib/suas/organizador.js** — 18.7 KB, 3 linhas, 26 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🔊 Fala (TTS), 🎤 Ditado, 🗜 ZIP, ☁️ Banco online, 📲 Instalável (PWA)
- Bibliotecas: CodeMirror, Firebase
- Algumas funções: $, fmtB, esc, u16, bytes, indice, dadosDe, texto, tipoDe, tituloDe, funcoesDe, fnv, r, assinatura, parecido

### organizador de códigos

**client/public/ferramentas/laboratorio-sk/ferramentas/organizador-codigos.html** — 21.0 KB, 258 linhas, 30 funções
- O que faz: "Organizador de Códigos" — telas/seções: 🗂 Organizador de Códigos · Grupos — botões: 🧽 Começar de novo · ⬇ ZIP organizado (pastas por tipo) · ⬇ Relatório (.md)
- Usa: 🔊 Fala (TTS), 🎤 Ditado, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: CodeMirror, Firebase
- Algumas funções: desligar, rol, desligar, rol, $, fmtB, esc, u16, bytes, indice, dadosDe, texto, tipoDe, tituloDe, funcoesDe

### organizador de documentos

**client/public/ferramentas/organizador.html** — 39.3 KB, 560 linhas, 35 funções
- O que faz: "Organizador de Documentos" — telas/seções: 📑 Organizador de Documentos · 1. Documento · Regras do padrão · Formato de saída · Linha ' + l.n + ' — botões: ⤒ Importar PDF · ⤒ Texto / colar · 🔢 Linhas organizadas · 🧩 Padrão (regras) · ✅ Resultado · ⤓ Baixar · ＋ Linha de dados · ＋ Ignorar linhas · ＋ Valor de cabeçalho · 💾 Salvar padrão
- Usa: 📄 PDF, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: pdf.js
- Fala com: cdnjs.cloudflare.com, cdn.jsdelivr.net
- Algumas funções: desligar, rol, desligar, rol, $, $$, esc, tipoDe, compDe, numDe, moedaPorData, lerPdf, organizar, deTexto, moldeDe

### organizador do celular

**client/public/ferramentas/mini-sk/js/86d-kits.js** — 48.4 KB, 86 linhas, 28 funções
- O que faz: "Organizador do Celular"
- Usa: 📝 Word
- Algumas funções: $, H, esc, data, aviso, api, acompanhar, pintar, resumo, quemFica, repetidos, rodape, grandes, apks, download
- 🚨 Tem marca da Replit (pode parar fora de lá).

### organizar

**client/public/ferramentas/cacabug/js/45-organizar.js** — 4.7 KB, 54 linhas, 5 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP
- Algumas funções: $, montar, analisar, num, zipar

### organizar core

**client/public/ferramentas/cacabug/js/lib/organizar-core.js** — 24.1 KB, 347 linhas, 22 funções
- O que faz: "========================================================================="
- Usa: 🔊 Fala (TTS), 🎤 Ditado, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho, 📲 Instalável (PWA)
- Bibliotecas: JSZip, CodeMirror
- Algumas funções: base, dir, ext, norm, slug, chaveConteudo, hash, assuntoDe, incompleto, ehModuloES, sintaxe, conversaColada, tentarConsertar, resumo, cortar

### pagination

**client/src/components/ui/pagination.tsx** — 2.7 KB, 118 linhas, 5 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: Pagination, PaginationLink, PaginationPrevious, PaginationNext, PaginationEllipsis

### painel do guia o que é cada app do maikon a versão atual e como usa

**client/public/ferramentas/meu-chat/js/34-guia.js** — 3.1 KB, 39 linhas, 4 funções
- O que faz: "🧭 Painel do Guia (16/11): o que é cada app do Maikon, a versão atual e COMO USA"
- Algumas funções: E, textoDe, pintar, iniciar

### painel processos

**client/src/pages/painel-processos.tsx** — 33.1 KB, 758 linhas, 14 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho
- Algumas funções: formatProcessoNumber, formatDate, formatDateTime, detectTribunal, PainelProcessos, searchByOab, addFromOabResult, addAllFromOab, addProcesso, refreshProcesso, toggleExpand, saveApelido, toggleStatus, copyAllData

### partes juntar (2 versões)

**client/public/ferramentas/ai-studio/js/partes-juntar.js** ⭐ mais completa — 10.7 KB, 108 linhas, 15 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Algumas funções: $, toast, esc, lerTam, gravarTam, dividir, pCaixa, baixar, copiar, abrir, pintar, digitou, mudou, clique, botao

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/partes-juntar.js** — 10.7 KB, 108 linhas, 15 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Algumas funções: $, toast, esc, lerTam, gravarTam, dividir, pCaixa, baixar, copiar, abrir, pintar, digitou, mudou, clique, botao

### pc extras (2 versões)

**client/public/ferramentas/ai-studio/js/pc-extras.js** ⭐ mais completa — 34.6 KB, 389 linhas, 44 funções
- O que faz: "========================================================================="
- Usa: 🔊 Fala (TTS), 🔎 OCR, 💾 Salva no aparelho
- Bibliotecas: Tesseract
- Fala com: cdn.jsdelivr.net
- Algumas funções: $id, tokenTerm, virouPC, acharTerminalPC, fim, sondar, fim, esc, lerPref, gravarPref, toast, decodificar, fotoEmTexto, carregarTesseract, ocr

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/pc-extras.js** — 34.6 KB, 389 linhas, 44 funções
- O que faz: "========================================================================="
- Usa: 🔊 Fala (TTS), 🔎 OCR, 💾 Salva no aparelho
- Bibliotecas: Tesseract
- Fala com: cdn.jsdelivr.net
- Algumas funções: $id, tokenTerm, virouPC, acharTerminalPC, fim, sondar, fim, esc, lerPref, gravarPref, toast, decodificar, fotoEmTexto, carregarTesseract, ocr

### perito de metadados

**client/public/ferramentas/mini-juridico/ferramentas/perito.html** — 112.7 KB, 1144 linhas, 109 funções
- O que faz: "Perito de Metadados" — telas/seções: Perito de Metadados · Arquivos para analisar · Dados do caso (opcional, deixa a análise mais forte) · O que foi encontrado · Relatório para o processo — botões: Ver exemplo fictício · Limpar tudo · Buscar coordenadas pelo endereço · Ouvir os achados · Copiar · Recuperar versão ' + (i + 1) + ' · Copiar texto do relatório · 📝 Baixar em Word (.doc) · 🖨 Imprimir ou salvar em PDF · Baixar relatório (.html)
- Usa: 🔊 Fala (TTS), 📄 PDF, 📝 Word, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: jsPDF
- Fala com: www.google.com, ns.adobe.com, nominatim.openstreetmap.org
- Algumas funções: desligar, rol, desligar, rol, EMBUTIDO, $, esc, latin1, deLatin1, juntar, utf8, decTexto, tamanhoTxt, sha256js, sha256

### perito html

**client/public/ferramentas/mini-juridico/js/lib/ferr/perito_html.js** — 112.1 KB, 3 linhas, 105 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🔊 Fala (TTS), 📄 PDF, 📝 Word, 🗜 ZIP
- Bibliotecas: jsPDF
- Fala com: www.google.com, ns.adobe.com, nominatim.openstreetmap.org
- Algumas funções: EMBUTIDO, $, esc, latin1, deLatin1, juntar, utf8, decTexto, tamanhoTxt, sha256js, sha256, inflar, inflarZlib, p2, mkData

### picotador base js peças comuns tela avisos baixar tamanhos

**client/public/ferramentas/mini-sk/js/lib/picotador/00-base.js** — 2.6 KB, 35 linhas, 0 funções
- O que faz: "Picotador — 00-base.js: peças comuns (tela, avisos, baixar, tamanhos). */"

### picotador de memória e backup

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/picotador.html** — 134.8 KB, 461 linhas, 116 funções
- O que faz: "Picotador de Memória e Backup" — telas/seções: ✂️ Picotador de Memória e Backup · ' + (varios ? '💾 Projetos do backup' : '🗜 O projeto') + ' · 💬 ' + cs.length + ' conversa(s) · ✂️ ' + PT.esc(conversa.titulo) + ' — botões: ☑ Todos · ☐ Nenhum · 🗜 Refazer o .zip · 🧠 Memória (' + m + ') · 🗜 .zip sem a memória · 💾 Backup só deste · 📥 Trazer para o Mini SK · 💾 Backup só com os marcados (.json) · 🗜 Marcados num .zip só · 📥 Trazer os marcados para o Mini SK
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: desligar, rol, desligar, rol, s, u, o, h, A, n, s, n, f, s, n

### picotador ler js descobre o que é o arquivo e transforma tudo num formato

**client/public/ferramentas/mini-sk/js/lib/picotador/10-ler.js** — 7.5 KB, 93 linhas, 6 funções
- O que faz: "Picotador — 10-ler.js: descobre o que é o arquivo e transforma tudo num formato"
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: ehMsg, doChatGPT, doClaude, doMarkdown, deJSON, deZip

### picotador mensagens js escolher a conversa marcar só o pedaço que quer

**client/public/ferramentas/mini-sk/js/lib/picotador/30-mensagens.js** — 12.9 KB, 129 linhas, 7 funções
- O que faz: "Picotador — 30-mensagens.js: escolher a conversa, marcar só o pedaço que quer,"
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: tokens, pintar, paraMD, paraMemoria, pintar, escolhidas, diario

### picotador projetos js backup de tudo projeto zip escolher projetos r

**client/public/ferramentas/mini-sk/js/lib/picotador/20-projetos.js** — 7.3 KB, 82 linhas, 2 funções
- O que faz: "Picotador — 20-projetos.js: backup de tudo / projeto .zip → escolher projetos, r"
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: nMem, resumo

### pje

**client/src/pages/pje.tsx** — 13.4 KB, 292 linhas, 5 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: ⚖️ DJEN/CNJ/tribunal
- Algumas funções: PjePage, handleBuscarNumero, handleBuscarPartes, handleCarregarMovimentos, formatDate

### pje processo judicial eletrônico

**server/routes/pje.ts** — 8.8 KB, 211 linhas, 4 funções
- O que faz: "* PJe — Processo Judicial Eletrônico"
- Usa: ⚖️ DJEN/CNJ/tribunal
- Fala com: pje.tjpe.jus.br, pje.tjma.jus.br, pje.tjba.jus.br, pje.tjce.jus.br, pje.tjal.jus.br, pje.tjrn.jus.br, pje.tjpb.jus.br, pje.tjse.jus.br, pje.tjpi.jus.br, pje.tjto.jus.br, pje.tjam.jus.br, pje.tjpa.jus.br, pje.tjac.jus.br, pje.tjap.jus.br, pje.tjro.jus.br, pje.tjrr.jus.br, eproc.trf1.jus.br, pje.trf3.jus.br, pje.trf5.jus.br, api-publica.datajud.cnj.jus.br
- Algumas funções: detectarTribunal, stateCode, trf, consultarDataJud

### plano b

**client/public/plano-b.js** — 41.7 KB, 390 linhas, 33 funções
- O que faz: "========================================================================="
- Usa: 🤖 IA, 📝 Word, ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho
- Fala com: cdn.jsdelivr.net, api.groq.com, openrouter.ai, api.openai.com, api.x.ai, api.perplexity.ai, generativelanguage.googleapis.com
- Algumas funções: banco, ler, gravar, json, uid, neonUrl, neonSql, tabela, garantir, neonCrud, lerColecao, provedorDa, todasChaves, escolherIA, streamIA

### plano core (2 versões)

**client/public/ferramentas/mini-sk/js/lib/plano-core.js** ⭐ mais completa — 15.2 KB, 171 linhas, 12 funções
- O que faz: "========================================================================="
- Usa: ☁️ Banco online
- Algumas funções: ext, uniq, normRota, arvore, andar, gerar, chave, dedup, temRota, tem, markdown, tab
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/cacabug/js/lib/plano-core.js** — 15.1 KB, 171 linhas, 12 funções
- O que faz: "========================================================================="
- Usa: ☁️ Banco online
- Algumas funções: ext, uniq, normRota, arvore, andar, gerar, chave, dedup, temRota, tem, markdown, tab
- 🚨 Tem marca da Replit (pode parar fora de lá).

### playground

**client/public/ferramentas/mini-sk/js/92-playground.js** — 31.8 KB, 450 linhas, 45 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: React
- Fala com: unpkg.com, cdn.jsdelivr.net
- Algumas funções: fs, App, fresh, M, s, p, esc, prepJSX, page, page0, add, comBanco, cleanPage, detectMode, build

### playground ia saulo

**client/public/ferramentas/cacabug/ferramentas/playground.js** — 48.4 KB, 3 linhas, 55 funções
- O que faz: "Playground IA — Saulo" — telas/seções: 📁 Meus Projetos · 🔑 Configurar IA · Playground IA — Saulo · ⚛️ React Playground — botões: 🌐 HTML · ⚛️ React · 🐍 Python · 📂 · 💾 Salvar · 💾➕ · 📁 · ⬇️ · 📊 · 📋
- Usa: 🤖 IA, 🎤 Ditado, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: React
- Fala com: unpkg.com, cdn.jsdelivr.net, generativelanguage.googleapis.com, api.openai.com
- Algumas funções: App, updateLineNumbers, saveCurrentTab, loadEditorContent, switchTab, updateTabs, switchMode, startQuickEdit, applyQuickEdit, cancelQuickEdit, togglePreviewSize, buildDocument, run, updatePreview, toggleAuto

### playground igual ao da replit tsx sem import js mostra o cons (3 versões)

**client/public/ferramentas/meu-chat/js/lib/playground-replit.js** ⭐ mais completa — 36.9 KB, 264 linhas, 37 funções
- O que faz: "▶ PLAYGROUND IGUAL AO DA REPLIT (20/11 · 26/12: TSX sem import, JS mostra o cons"
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip, React
- Fala com: unpkg.com, cdn.jsdelivr.net
- Algumas funções: ESC, App, completo, limparDoc, detectar, preJSX, docHTML, p, f, docReact, mdHtml, inl, fechar, docReactViva, documento
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/mini-juridico/js/lib/playground-replit.js** — 36.9 KB, 264 linhas, 37 funções
- O que faz: "▶ PLAYGROUND IGUAL AO DA REPLIT (20/11 · 26/12: TSX sem import, JS mostra o cons"
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip, React
- Fala com: unpkg.com, cdn.jsdelivr.net
- Algumas funções: ESC, App, completo, limparDoc, detectar, preJSX, docHTML, p, f, docReact, mdHtml, inl, fechar, docReactViva, documento
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/um-por-um/js/lib/playground-replit.js** — 36.9 KB, 264 linhas, 37 funções
- O que faz: "▶ PLAYGROUND IGUAL AO DA REPLIT (20/11 · 26/12: TSX sem import, JS mostra o cons"
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip, React
- Fala com: unpkg.com, cdn.jsdelivr.net
- Algumas funções: ESC, App, completo, limparDoc, detectar, preJSX, docHTML, p, f, docReact, mdHtml, inl, fechar, docReactViva, documento
- 🚨 Tem marca da Replit (pode parar fora de lá).

### plugins e g esbuild plugin pino may use require to resolve dependencies

**build-server.mjs** — 3.5 KB, 133 linhas, 1 funções
- O que faz: "Plugins (e.g. 'esbuild-plugin-pino') may use `require` to resolve dependencies"
- Usa: 🔊 Fala (TTS), 🔎 OCR, ☁️ Banco online
- Bibliotecas: pdf.js, Tesseract, Firebase
- Algumas funções: buildAll

### ponte

**client/public/ferramentas/mini-sk/js/84-ponte.js** — 3.6 KB, 68 linhas, 4 funções
- O que faz: "========================================================================="
- Fala com: seu-usuario.github.io
- Algumas funções: fs, endereco, arquivosDoProjeto, mandarCirurgiao

### ponte com o laboratório quando o meu chat está dentro do laboratório aba

**client/public/ferramentas/meu-chat/js/95-ponte-lab.js** — 1.1 KB, 20 linhas, 0 funções
- O que faz: "🔬 Ponte com o Laboratório: quando o Meu Chat está DENTRO do Laboratório (aba 🤖"

### ponte com quem abriu o ai studio caça bug jurídico (2 versões)

**client/public/ferramentas/ai-studio/js/ponte-pai.js** ⭐ mais completa — 1.8 KB, 28 linhas, 2 funções
- O que faz: "🔗 Ponte com quem abriu o AI Studio (Caça-Bug, jurídico…) — 04/12"
- Algumas funções: colar, avisar

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/ponte-pai.js** — 1.8 KB, 28 linhas, 2 funções
- O que faz: "🔗 Ponte com quem abriu o AI Studio (Caça-Bug, jurídico…) — 04/12"
- Algumas funções: colar, avisar

### ponte do datajud cnj a api pública não deixa ser chamada direto do navega

**client/public/ferramentas/mini-juridico/netlify/functions/datajud.js** — 1.3 KB, 14 linhas, 0 funções
- O que faz: "📡 Ponte do DataJud (CNJ) — a API pública não deixa ser chamada direto do navega"
- Usa: ⚖️ DJEN/CNJ/tribunal
- Fala com: api-publica.datajud.cnj.jus.br

### ponte do gemini chave nova aq e a antiga aiza

**server/gemini-ponte.ts** — 8.2 KB, 140 linhas, 6 funções
- O que faz: "* Ponte do Gemini — chave nova "AQ." (e a antiga "AIza")."
- Usa: 🤖 IA
- Fala com: generativelanguage.googleapis.com
- Algumas funções: partes, corpoNativo, erroOpenAI, chat, pedaco, modelos

### popover

**client/src/components/ui/popover.tsx** — 1.3 KB, 32 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### porteiro raio x e testador de apis (3 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/testador-apis.html** ⭐ mais completa — 147.6 KB, 407 linhas, 149 funções
- O que faz: "Porteiro — Raio-X e Testador de APIs" — telas/seções: 🧪 Testador de APIs · 1. 📂 Projeto · 2. 🔎 O que achei · 🩻 Raio-X do projeto · 3. ▶ Testar — botões: 📁 Escolher uma pasta · 🛣 Rotas do servidor · 📞 Chamadas da tela · ❗ Problemas · 🌐 Sites de fora e chaves · 🏗 Estrutura · 🗄 Banco · 🐞 Erros · 🔧 Replit e Autofix · ▶ Testar TODAS as rotas
- Usa: 🤖 IA, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip, Tailwind, Supabase, Firebase
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, generativelanguage.googleapis.com, api.groq.com, openrouter.ai
- Algumas funções: desligar, rol, s, u, o, h, A, n, s, n, f, s, n, s, h
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/testador-apis.html** — 147.6 KB, 407 linhas, 149 funções
- O que faz: "Porteiro — Raio-X e Testador de APIs" — telas/seções: 🧪 Testador de APIs · 1. 📂 Projeto · 2. 🔎 O que achei · 🩻 Raio-X do projeto · 3. ▶ Testar — botões: 📁 Escolher uma pasta · 🛣 Rotas do servidor · 📞 Chamadas da tela · ❗ Problemas · 🌐 Sites de fora e chaves · 🏗 Estrutura · 🗄 Banco · 🐞 Erros · 🔧 Replit e Autofix · ▶ Testar TODAS as rotas
- Usa: 🤖 IA, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip, Tailwind, Supabase, Firebase
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, generativelanguage.googleapis.com, api.groq.com, openrouter.ai
- Algumas funções: desligar, rol, s, u, o, h, A, n, s, n, f, s, n, s, h
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/cacabug/ferramentas/porteiro.js** — 149.0 KB, 3 linhas, 147 funções
- O que faz: "Porteiro — Raio-X e Testador de APIs" — telas/seções: 🧪 Testador de APIs · 1. 📂 Projeto · 2. 🔎 O que achei · 🩻 Raio-X do projeto · 3. ▶ Testar — botões: 📁 Escolher uma pasta · 🛣 Rotas do servidor · 📞 Chamadas da tela · ❗ Problemas · 🌐 Sites de fora e chaves · 🏗 Estrutura · 🗄 Banco · 🐞 Erros · 🔧 Replit e Autofix · ▶ Testar TODAS as rotas
- Usa: 🤖 IA, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip, Tailwind, Supabase, Firebase
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, generativelanguage.googleapis.com, api.groq.com, openrouter.ai
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).

### prazos

**client/src/pages/prazos.tsx** — 17.4 KB, 392 linhas, 12 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: diasRestantes, formatDate, PrazosPage, load, handleSolicitarNotificacoes, handleRegistrarFcm, handleTestarNotificacao, openNew, openEdit, handleSave, handleDelete, handleStatus

### prazos processuais push notifications fcm

**server/routes/prazos.ts** — 12.2 KB, 249 linhas, 7 funções
- O que faz: "* Prazos processuais + Push Notifications FCM"
- Fala com: fcm.googleapis.com
- Algumas funções: getFcmConfig, sendFcmNotification, sendFcmToAll, semBanco, lerLocal, gravarLocal, checkPrazosAndNotify

### preparador universal (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/preparador.html** ⭐ mais completa — 148.8 KB, 836 linhas, 128 funções
- O que faz: "Preparador Universal" — telas/seções: 🧰 Preparador Universal · 1. Importar o projeto · 2. O que tem dentro · Qual app preparar? · 3. Como vai se chamar — botões: ⚙️ Preparar · ⬇ Salvar · 📤 Enviar (Arquivos, Drive, WhatsApp…) · ⬇ Salvar só o site · 📤 Enviar só o site
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip, Tailwind
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: desligar, rol, desligar, rol, s, u, o, h, A, n, s, n, f, s, n
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/cacabug/ferramentas/preparador.js** — 150.0 KB, 3 linhas, 126 funções
- O que faz: "Preparador Universal" — telas/seções: 🧰 Preparador Universal · 1. Importar o projeto · 2. O que tem dentro · Qual app preparar? · 3. Como vai se chamar — botões: ⚙️ Preparar · ⬇ Salvar · 📤 Enviar (Arquivos, Drive, WhatsApp…) · ⬇ Salvar só o site · 📤 Enviar só o site
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip, Tailwind
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).

### preparar prints para ia (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/preparar-prints.html** ⭐ mais completa — 26.1 KB, 793 linhas, 16 funções
- O que faz: "Preparar Prints para IA" — telas/seções: 🖼️ Preparar Prints para IA — botões: 🖼️ Juntar tudo em 1 imagem · 🗑️ Limpar · ⬇️ Baixar imagem · 📋 Copiar como código · 📦 Reduzir todas · 💻 Converter para código · 📋 Copiar tudo · ✕ · ⬇️
- Usa: 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Algumas funções: desligar, rol, trocarAba, adicionarImagens, soltarArquivos, atualizarGrade, removerImagem, limparImagens, gerarMosaico, baixarMosaico, copiarMosaicoBase64, reduzirTodas, converterBase64, copiarBase64, reduzirImagem

**client/public/ferramentas/cacabug/ferramentas/preparar-prints.js** — 25.9 KB, 3 linhas, 14 funções
- O que faz: "Preparar Prints para IA" — telas/seções: 🖼️ Preparar Prints para IA — botões: 🖼️ Juntar tudo em 1 imagem · 🗑️ Limpar · ⬇️ Baixar imagem · 📋 Copiar como código · 📦 Reduzir todas · 💻 Converter para código · 📋 Copiar tudo · ✕ · ⬇️
- Usa: 📂 Abre arquivos
- Algumas funções: trocarAba, adicionarImagens, soltarArquivos, atualizarGrade, removerImagem, limparImagens, gerarMosaico, baixarMosaico, copiarMosaicoBase64, reduzirTodas, converterBase64, copiarBase64, reduzirImagem, baixarImagem

### previa

**client/public/ferramentas/um-por-um/js/60-previa.js** — 5.6 KB, 17 linhas, 9 funções
- O que faz: "60-previa */"
- Algumas funções: m, conjunto, lista, achaIndex, espiar, rodar, pintarLista, desenhar, paginaMontada

### previa viva (6 versões)

**client/public/ferramentas/ai-studio/js/previa-viva.js** ⭐ mais completa — 13.4 KB, 128 linhas, 16 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Bibliotecas: Tailwind
- Fala com: cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com
- Algumas funções: ext, b64, carregarBabel, montar, dirDe, norm, achar, resolver, dataUri, cssCom, modulo, visita, aviso, achar, bin

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/previa-viva.js** — 13.4 KB, 128 linhas, 16 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Bibliotecas: Tailwind
- Fala com: cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com
- Algumas funções: ext, b64, carregarBabel, montar, dirDe, norm, achar, resolver, dataUri, cssCom, modulo, visita, aviso, achar, bin

**client/public/ferramentas/meu-chat/js/lib/previa-viva.js** — 13.4 KB, 128 linhas, 16 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Bibliotecas: Tailwind
- Fala com: cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com
- Algumas funções: ext, b64, carregarBabel, montar, dirDe, norm, achar, resolver, dataUri, cssCom, modulo, visita, aviso, achar, bin

**client/public/ferramentas/mini-juridico/js/lib/previa-viva.js** — 13.4 KB, 128 linhas, 16 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Bibliotecas: Tailwind
- Fala com: cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com
- Algumas funções: ext, b64, carregarBabel, montar, dirDe, norm, achar, resolver, dataUri, cssCom, modulo, visita, aviso, achar, bin

**client/public/ferramentas/um-por-um/js/lib/previa-viva.js** — 13.4 KB, 128 linhas, 16 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Bibliotecas: Tailwind
- Fala com: cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com
- Algumas funções: ext, b64, carregarBabel, montar, dirDe, norm, achar, resolver, dataUri, cssCom, modulo, visita, aviso, achar, bin

**client/public/ferramentas/um-por-um/js/55-previa-viva.js** — 10.5 KB, 26 linhas, 16 funções
- O que faz: "previa-viva */"
- Usa: 💾 Salva no aparelho
- Bibliotecas: Tailwind
- Fala com: cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com
- Algumas funções: ext, b64, carregarBabel, montar, dirDe, norm, achar, resolver, dataUri, cssCom, modulo, visita, aviso, achar, bin

### processar

**client/public/ferramentas/mini-juridico/js/20-processar.js** — 14.0 KB, 156 linhas, 9 funções
- O que faz: "========================================================================="
- Usa: 📝 Word, 💾 Salva no aparelho
- Algumas funções: $, montar, pintarAcoes, conta, receber, tentar, executar, andamento, podar

### processar abas

**client/public/ferramentas/mini-juridico/js/23-processar-abas.js** — 9.0 KB, 132 linhas, 11 funções
- O que faz: "========================================================================="
- Algumas funções: agrupar, tem, recados, t, hospedar, ir, grudar, contar, montar, ligarTerminal, comecar

### processos e jurisprudência cnj

**client/public/ferramentas/mini-juridico/ferramentas/datajud.html** — 17.4 KB, 168 linhas, 18 funções
- O que faz: "Processos e Jurisprudência (CNJ)" — telas/seções: Processos e jurisprudência · ⭐ Processos que acompanho · ' + esc(s.classe && s.classe.nome) + ' · ' + esc(s.grau || '') + ' · Movimentações (' + movs.length + ') — botões: 📡 Acompanhar processo (DataJud) · 🔎 Jurisprudência na fonte · 🔍 Consultar · ⭐ Acompanhar este · 🔄 Ver novidades em todos · Guardar · Ver · ✕
- Usa: ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho, 📲 Instalável (PWA)
- Fala com: seu-site.netlify.app, api-publica.datajud.cnj.jus.br, scon.stj.jus.br, jurisprudencia.stf.jus.br, www5.tjmg.jus.br, pangeabnp.pdpj.jus.br, www.google.com
- Algumas funções: desligar, rol, desligar, rol, $, esc, ler, gravar, so, mascara, tribunal, chamar, dataBR, render, ultimaMov

### procurar e substituir

**client/public/ferramentas/cacabug/ferramentas/procurar.js** — 24.6 KB, 3 linhas, 17 funções
- O que faz: "Procurar e Substituir" — telas/seções: 🔍 Procurar e Substituir — botões: 🔄 Substituir tudo · 🔢 Contar quantas vezes aparece · 🗑️ Limpar tudo · 📋 Copiar código corrigido · ♻️ Usar como nova entrada · ➕ Adicionar mais um par · 🗑️ Limpar · 🗑️ Limpar histórico · ✕
- Usa: 🤖 IA
- Fala com: generativelanguage.googleapis.com, openapi.monica.im
- Algumas funções: trocarAba, preencherAtalho, contarOcorrencias, fazerSubstituicao, copiarResultado, copiarMulti, usarComoEntrada, limparTudo, adicionarPar, removerPar, fazerMultiplo, limparMultiplo, atualizarHistorico, limparHistorico, escapeRegex
- 🚨 Tem marca da Replit (pode parar fora de lá).

### progress

**client/src/components/ui/progress.tsx** — 792 B, 29 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### projeto (2 versões)

**client/public/ferramentas/um-por-um/js/10-projeto.js** ⭐ mais completa — 10.6 KB, 35 linhas, 12 funções
- O que faz: "10-projeto */"
- Usa: 🗜 ZIP, 🐙 GitHub, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: api.github.com, github.com, raw.githubusercontent.com
- Algumas funções: lerZip, importar, ghTok, gh, b64txt, importarRepo, pega, ligarGH, $, ir, grupo, desenhar
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/cacabug/js/30-projeto.js** — 13.1 KB, 215 linhas, 16 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP, 📲 Instalável (PWA)
- Algumas funções: listar, pegar, entradasDe, guardar, escolher, apagar, arquivoZip, semExt, importarArquivos, texto, raizComum, mascara, examinarIndex, diagnostico, tem
- 🚨 Tem marca da Replit (pode parar fora de lá).

### projeto lab (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/projeto-lab.html** ⭐ mais completa — 155.5 KB, 2009 linhas, 149 funções
- O que faz: "Projeto Lab" — telas/seções: 📂 Carregar projeto · ⚙️ Configurações da IA · 🔬 Projeto Lab — raio-x de projetos · 🧩 O que tem dentro · 👁️ Pastas e arquivos ocultos — botões: 📂 · ✕ · ⇄ · 🤖 IA · ⚙️ · 📊 Resumo · 📁 Arquivos · 🩺 Problemas 0 · 📦 Dependências · 🔌 API
- Usa: 🤖 IA, 📝 Word, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: Tailwind
- Fala com: api.openai.com, api.groq.com, openrouter.ai, api.deepseek.com, api.mistral.ai, api.x.ai, generativelanguage.googleapis.com, api.anthropic.com
- Algumas funções: desligar, rol, desligar, rol, $, esc, tick, R, fmtSize, fmtDate, normPath, dirname, basename, extOf, joinPath
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/cacabug/ferramentas/projeto-lab.js** — 156.9 KB, 3 linhas, 145 funções
- O que faz: "Projeto Lab" — telas/seções: 📂 Carregar projeto · ⚙️ Configurações da IA · 🔬 Projeto Lab — raio-x de projetos · 🧩 O que tem dentro · 👁️ Pastas e arquivos ocultos — botões: 📂 · ✕ · ⇄ · 🤖 IA · ⚙️ · 📊 Resumo · 📁 Arquivos · 🩺 Problemas 0 · 📦 Dependências · 🔌 API
- Usa: 🤖 IA, 📝 Word, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho
- Bibliotecas: Tailwind
- Fala com: api.openai.com, api.groq.com, openrouter.ai, api.deepseek.com, api.mistral.ai, api.x.ai, generativelanguage.googleapis.com, api.anthropic.com
- Algumas funções: $, esc, tick, R, fmtSize, fmtDate, normPath, dirname, basename, extOf, joinPath, hex, inflate, mask, lineFinder
- 🚨 Tem marca da Replit (pode parar fora de lá).

### prontos comandos prontos aperta e roda sozinho no terminal conectado te

**client/public/ferramentas/um-por-um/js/72-prontos.js** — 5.1 KB, 35 linhas, 0 funções
- O que faz: "72-prontos — ⚡ Comandos prontos: aperta e roda sozinho no terminal conectado (Te"

### push fcm

**client/src/pages/configuracoes.tsx** — 76.5 KB, 1586 linhas, 17 funções
- O que faz: "v1.4.0 — Push FCM"
- Usa: 🤖 IA, ⚖️ DJEN/CNJ/tribunal, ☁️ Banco online, 💾 Salva no aparelho
- Bibliotecas: Firebase
- Fala com: aistudio.google.com, platform.openai.com, console.anthropic.com, console.groq.com, www.perplexity.ai, openrouter.ai, console.x.ai, api.together.xyz, console.mistral.ai, datajud-wiki.cnj.jus.br, api.groq.com, api.x.ai, neon.tech, console.cloud.google.com, developers.google.com, console.firebase.google.com, birdid.com.br, certificado.vidaas.com.br, meuservidor.com, developer.android.com
- Algumas funções: Configuracoes, toggleShow, setField, handleSave, handleTestKey, handleDetectKey, handleTestDb, handleLoadTables, handleRunQuery, handleSavePassword, handleSaveServerUrl, handlePingServer, handleLoadEnvVars, handleAdminQuery, formatUptime

### pwa builder gerador de instalação (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/pwa-builder.html** ⭐ mais completa — 29.2 KB, 839 linhas, 15 funções
- O que faz: "🔧 PWA Builder — Gerador de Instalação" — telas/seções: 🔧 PWA Builder · ⚠️ Erro · ${name} — botões: 🔧 Gerar Tudo · 📄 Baixar manifest.json · ⚙️ Baixar service-worker.js · 🌐 Baixar index.html
- Usa: 💾 Salva no aparelho, 📲 Instalável (PWA)
- Algumas funções: desligar, rol, toggleProjectOptions, updateIconPreview, generateManifest, generateSW, generateHTML, generateIconBlob, downloadFile, downloadManifest, downloadSW, downloadHTML, generateAll, showOutput, showAlert

**client/public/ferramentas/cacabug/ferramentas/pwa-builder.js** — 29.1 KB, 3 linhas, 13 funções
- O que faz: "🔧 PWA Builder — Gerador de Instalação" — telas/seções: 🔧 PWA Builder · ⚠️ Erro · ${name} — botões: 🔧 Gerar Tudo · 📄 Baixar manifest.json · ⚙️ Baixar service-worker.js · 🌐 Baixar index.html
- Usa: 📲 Instalável (PWA)
- Algumas funções: toggleProjectOptions, updateIconPreview, generateManifest, generateSW, generateHTML, generateIconBlob, downloadFile, downloadManifest, downloadSW, downloadHTML, generateAll, showOutput, showAlert

### pwa corrector simples e funcional

**client/public/ferramentas/cacabug/ferramentas/pwa.js** — 24.0 KB, 3 linhas, 25 funções
- O que faz: "PWA Corrector - Simples e Funcional" — telas/seções: ✏️ PWA Corrector - Gerar e Corrigir Código · 📋 Templates Prontos · ⚙️ Gerar Código · Gerar Código Customizado · Corrigir Código — botões: ✏️ Custom · 🔧 Corrigir · 🔄 Refatorar · 🚀 Gerar · ✅ Validar · 🎨 Formatar · 🔍 Analisar · 💾 Salvar · 📋 Copiar · ⬇️ Baixar
- Usa: 💾 Salva no aparelho
- Algumas funções: mostrarToast, mudarAba, mostrarHistorico, fecharModal, carregarTemplate, gerarCodigoCustom, exemplo, corrigirCodigo, refatorarCodigo, validarCodigo, formatarCodigo, analisarCodigo, salvarArquivo, salvarHistorico, carregarHistorico

### pwa install

**client/src/components/pwa-install.tsx** — 2.4 KB, 72 linhas, 4 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 💾 Salva no aparelho
- Algumas funções: PwaInstallBanner, handler, handleInstall, handleDismiss

### quando o reconhecimento de voz do navegador não funciona programa do

**client/src/lib/ouvir.ts** — 1.8 KB, 36 linhas, 4 funções
- O que faz: "🎤 24/12: quando o reconhecimento de voz do navegador NÃO funciona (programa do"
- Usa: 🎤 Ditado, 📂 Abre arquivos, 📷 Câmera
- Algumas funções: precisaGravar, estaGravando, comecarGravacao, pararETranscrever

### r receitas

**client/public/ferramentas/meu-chat/js/89r-receitas.js** — 11.8 KB, 118 linhas, 15 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho, 📂 Abre arquivos
- Algumas funções: $, todas, gravar, tipoDe, tituloDe, guardar, doMD, md, painel, pintar, form, clique, enfeitar, code, botaoTopo

### radio group

**client/src/components/ui/radio-group.tsx** — 1.4 KB, 43 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### raio x

**client/public/ferramentas/cacabug/ferramentas/raiox.js** — 32.2 KB, 3 linhas, 13 funções
- O que faz: "Raio-X" — telas/seções: ' + LB.esc(titulo) + ' · 🔍 Raio-X de APK e .EXE — botões: Cancelar · OK · ' + LB.esc(sim || 'Sim') + ' · ⬇ Relatório (.md) · 📋 Copiar relatório · ⬇ Baixar desmontado (.zip) · ➕ Abrir a parte web como projeto · 🤖 Perguntar à IA
- Usa: 🔊 Fala (TTS), 🎤 Ditado, 📄 PDF, 📝 Word, 🗜 ZIP, 🔎 OCR, ⚖️ DJEN/CNJ/tribunal, ☁️ Banco online, 📂 Abre arquivos
- Bibliotecas: jsPDF, pdf.js, JSZip, Tesseract, mammoth, docx, Tailwind, Firebase
- Algumas funções: P, mascara, kb, examinar, tam, tem, inflar, textoAscii, examinarExe, busca, temTexto, tela, mostrar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### raio x da pasta

**client/public/ferramentas/cacabug/ferramentas/raio-x-pasta.js** — 20.0 KB, 3 linhas, 14 funções
- O que faz: "Raio-X da Pasta" — telas/seções: 🗂 Raio-X da Pasta · 📦 Levar só o que presta · ' + esc(FONTE.nome) + ' — botões: 📦 Escolher o .zip (qualquer tamanho) · 📁 Escolher a pasta · 📦 Montar o .zip com o que está marcado · ⬇ · ✕ · 👁
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: $, esc, fmt, pausa, indiceZip, u64, bytesDe, SUSPEITO, st, montar, somar, linhaArq, pintar, baixar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### raio x de pacotes

**client/public/ferramentas/cacabug/ferramentas/raiox-pacotes.js** — 116.0 KB, 3 linhas, 110 funções
- O que faz: "Raio-X de Pacotes" — telas/seções: 🩻 Raio-X de Pacotes · 📊 Relatório de todas as versões · 🔁 O que mudou de uma para a seguinte · 📂 O que tem dentro — botões: ⬇ Baixar o relatório (.md)
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).

### raio x de projetos

**client/public/ferramentas/cacabug/ferramentas/raiox-projetos.js** — 93.4 KB, 3 linhas, 94 funções
- O que faz: "Raio-X de Projetos" — telas/seções: Raio-X de Projetos · Versão base · Versão para comparar · O que cada aba faz · ' + title + ' — botões: Copiar relatório · Baixar relatório (.md) · Projetos · Diagnóstico · Comparar A × B · Histórico (.git) · Trocar A ↔ B · Carregar exemplo · Projeto A · Projeto B
- Usa: 📝 Word, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho
- Bibliotecas: JSZip, mammoth, Monaco, Supabase, Firebase
- Algumas funções: extOf, isTextPath, stripRoot, newProject, addFile, countLines, projectFromZip, projectFromFolder, projectFromObject, isMap, isMinified, isBuildPath, scan, snippetAt, maskSecret
- 🚨 Tem marca da Replit (pode parar fora de lá).

### raio x de zip (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/raio-x-zip.html** ⭐ mais completa — 21.4 KB, 204 linhas, 18 funções
- O que faz: "Raio-X de ZIP" — telas/seções: 🩻 Raio-X de ZIP · 📋 Plano — botões: 🩻 Fazer o raio-X · ⏹ Parar · Copiar o plano
- Usa: 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Algumas funções: desligar, rol, desligar, rol, $, fmtB, u16, bytes, indice, nome, dadosDe, tampar, CRC, crc32, zipar
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/cacabug/ferramentas/raiox-zip.js** — 20.2 KB, 3 linhas, 16 funções
- O que faz: "Raio-X de ZIP" — telas/seções: 🩻 Raio-X de ZIP · 📋 Plano — botões: 🩻 Fazer o raio-X · ⏹ Parar · Copiar o plano
- Usa: 🗜 ZIP, ☁️ Banco online
- Algumas funções: $, fmtB, u16, bytes, indice, nome, dadosDe, tampar, CRC, crc32, zipar, raioX, status, visitar, inputs
- 🚨 Tem marca da Replit (pode parar fora de lá).

### rascunho g rascunho montar uma versão nova arquivo por arquiv

**client/public/ferramentas/um-por-um/js/45-rascunho.js** — 12.3 KB, 93 linhas, 9 funções
- O que faz: "45-rascunho (20/12-G) · 📝 RASCUNHO — montar uma VERSÃO NOVA, arquivo por arquiv"
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip
- Algumas funções: ler, gravar, contar, atualizaBotao, nomeDoCodigo, guardar, abrir, linha, pega

### receitas (2 versões)

**client/public/ferramentas/ai-studio/js/receitas.js** ⭐ mais completa — 38.2 KB, 431 linhas, 45 funções
- O que faz: "========================================================================="
- Usa: 🔊 Fala (TTS), 📝 Word, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: cdn.jsdelivr.net
- Algumas funções: $id, toast, esc, pausa, ler, gravar, tipoDe, ehJsDePagina, nomeDe, noPC, temTerminal, ehCel, ligado, ligarTerminal, precisa

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/receitas.js** — 38.2 KB, 431 linhas, 45 funções
- O que faz: "========================================================================="
- Usa: 🔊 Fala (TTS), 📝 Word, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: cdn.jsdelivr.net
- Algumas funções: $id, toast, esc, pausa, ler, gravar, tipoDe, ehJsDePagina, nomeDe, noPC, temTerminal, ehCel, ligado, ligarTerminal, precisa

### receitas leitor (4 versões)

**client/public/ferramentas/ai-studio/js/receitas-leitor.js** ⭐ mais completa — 7.2 KB, 113 linhas, 10 funções
- O que faz: "========================================================================="
- Algumas funções: tipo, nomeDe, consertaJSON, deObjeto, deJSON, anda, deBlocos, ler, limpo, juntar

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/receitas-leitor.js** — 7.2 KB, 113 linhas, 10 funções
- O que faz: "========================================================================="
- Algumas funções: tipo, nomeDe, consertaJSON, deObjeto, deJSON, anda, deBlocos, ler, limpo, juntar

**client/public/ferramentas/mini-juridico/js/lib/receitas-leitor.js** — 7.2 KB, 113 linhas, 10 funções
- O que faz: "========================================================================="
- Algumas funções: tipo, nomeDe, consertaJSON, deObjeto, deJSON, anda, deBlocos, ler, limpo, juntar

**client/public/ferramentas/mini-sk/js/lib/receitas-leitor.js** — 7.2 KB, 113 linhas, 10 funções
- O que faz: "========================================================================="
- Algumas funções: tipo, nomeDe, consertaJSON, deObjeto, deJSON, anda, deBlocos, ler, limpo, juntar

### receitas receitas e playground o que você guarda não se perde

**client/public/ferramentas/um-por-um/js/58-receitas.js** — 9.4 KB, 77 linhas, 10 funções
- O que faz: "58-receitas (25/12) · 📒 RECEITAS e PLAYGROUND — o que você guarda NÃO se perde"
- Usa: 💾 Salva no aparelho, 📂 Abre arquivos
- Algumas funções: todas, gravar, tipoDe, tituloDe, guardar, doMD, pintar, form, mdDeTodas, montar

### reconhecer a mesma peça no meu chat no sk jurídico html e no ba (2 versões)

**client/public/ferramentas/meu-chat/js/lib/reconhecer.js** ⭐ mais completa — 12.2 KB, 126 linhas, 10 funções
- O que faz: "♻️ RECONHECER (18/11) — a mesma peça no Meu Chat, no SK Jurídico HTML e no 🗄 Ba"
- Algumas funções: vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/mini-juridico/js/lib/reconhecer.js** — 12.2 KB, 126 linhas, 10 funções
- O que faz: "♻️ RECONHECER (18/11) — a mesma peça no Meu Chat, no SK Jurídico HTML e no 🗄 Ba"
- Algumas funções: vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown
- 🚨 Tem marca da Replit (pode parar fora de lá).

### recorta e monta

**client/public/ferramentas/cacabug/ferramentas/recorta-monta.js** — 21.4 KB, 3 linhas, 16 funções
- O que faz: "Recorta e Monta" — telas/seções: ✂️ Recorta e Monta — sem IA, não gasta crédito · Minha montagem — botões: 📚 Projetos (de onde tirar) · 🧩 Minha montagem · 📦 Importar .zip · 📁 Pasta · 📄 Arquivos · ❓ Como usar · ➕ Arquivo novo · 🧱 Começar com index + css + js · ▶ Prévia · ⬇ Baixar .zip
- Usa: 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Algumas funções: $, aviso, MONT, salvarMont, carregarZip, fechaChave, pedacos, add, pintarProj, verArquivo, etiqueta, sugerido, levar, pintarMont, editar

### regras

**client/public/ferramentas/mini-juridico/js/25-regras.js** — 17.6 KB, 160 linhas, 14 funções
- O que faz: "========================================================================="
- Algumas funções: $, adicionarPacote, tirarRepetidas, carregar, paraIA, textoMotor, eEditado, ligarMotor, pintarSel, mostrar, montar, exportar, pintar, clique

### relatorios

**client/public/ferramentas/cacabug/js/50-relatorios.js** — 3.9 KB, 50 linhas, 6 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP
- Algumas funções: guardar, listar, nomeArq, cabecalho, montar, zipTodos

### replicador de projeto

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/ferramentas/replicador.html** — 37.7 KB, 808 linhas, 35 funções
- O que faz: "Replicador de Projeto" — telas/seções: Importe o ZIP do projeto · 📊 Projeto · 📦 Dependências ( 0 ) · 📋 package.json · 💻 Comandos para recriar — botões: 📦 Importar · 📄 Arquivos · 🔍 Análise · 🤖 Assistente IA · + Novo ZIP · ✕ · ☰ Arquivos · 📋 Copiar · ⬇ Baixar · 🤖 Analisar com IA
- Usa: 🤖 IA, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip, Tailwind, Supabase
- Fala com: registry.npmjs.org, generativelanguage.googleapis.com, api.groq.com, api.openai.com
- Algumas funções: desligar, rol, desligar, rol, goTab, toggleFilePanel, loadZip, processZip, root, renderFileList, filterFiles, openFile, copyViewer, downloadViewer, sendFileToAI
- 📎 Depende de arquivos .js separados (precisa deles junto).

### repo terminal

**client/public/ferramentas/meu-chat/js/88-repo-terminal.js** — 21.1 KB, 225 linhas, 30 funções
- O que faz: "========================================================================="
- Usa: 🐙 GitHub, 📂 Abre arquivos
- Fala com: api.github.com, github.com
- Algumas funções: $, pausa, pCaixa, gh, b64, deB64, enc, mandarArq, carregarArvore, painelRepo, mostrar, listar, mandarCodigo, ligado, termOn

### repositório como banco comum aos apps (4 versões)

**client/public/ferramentas/ai-studio/js/sk-repo.js** ⭐ mais completa — 9.6 KB, 90 linhas, 17 funções
- O que faz: "☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12)"
- Usa: 🐙 GitHub, 💾 Salva no aparelho
- Fala com: api.github.com
- Algumas funções: ler, gravar, esc, tam, gh, eu, repoPronto, b64, mandar, listar, trazer, apagar, instalar, painel, pintar
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/sk-repo.js** — 9.6 KB, 90 linhas, 17 funções
- O que faz: "☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12)"
- Usa: 🐙 GitHub, 💾 Salva no aparelho
- Fala com: api.github.com
- Algumas funções: ler, gravar, esc, tam, gh, eu, repoPronto, b64, mandar, listar, trazer, apagar, instalar, painel, pintar
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/cacabug/js/lib/sk-repo.js** — 9.6 KB, 90 linhas, 17 funções
- O que faz: "☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12)"
- Usa: 🐙 GitHub, 💾 Salva no aparelho
- Fala com: api.github.com
- Algumas funções: ler, gravar, esc, tam, gh, eu, repoPronto, b64, mandar, listar, trazer, apagar, instalar, painel, pintar
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/sk-repo.js** — 9.6 KB, 90 linhas, 17 funções
- O que faz: "☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12)"
- Usa: 🐙 GitHub, 💾 Salva no aparelho
- Fala com: api.github.com
- Algumas funções: ler, gravar, esc, tam, gh, eu, repoPronto, b64, mandar, listar, trazer, apagar, instalar, painel, pintar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### reserva do gemini se o google tirar um modelo do ar erro not

**server/gemini-reserva.ts** — 2.6 KB, 45 linhas, 4 funções
- O que faz: "🛟 Reserva do Gemini (15/11): se o Google tirar um modelo do ar (erro 404 / NOT_"
- Algumas funções: texto, sumiu, semCota, ocupado

### resizable

**client/src/components/ui/resizable.tsx** — 1.7 KB, 46 linhas, 2 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: ResizablePanelGroup, ResizableHandle

### restaurador universal (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/desmontador-backup.html** ⭐ mais completa — 147.2 KB, 637 linhas, 133 funções
- O que faz: "Restaurador Universal" — telas/seções: ♻️ Restaurador Universal v21/11-A · O que eu reconheci — botões: 📂 Escolher backups · ⬇ Baixar tudo (.zip com as pastas) · 🤖 Mandar tudo para a IA (conversa) · ⬇ · 📋 Copiar o código · ⛶ Tela cheia · 📋 Copiar · ✕ Fechar
- Usa: 📝 Word, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: desligar, rol, desligar, rol, s, u, o, h, A, n, s, n, f, s, n
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/cacabug/ferramentas/restaurador.js** — 148.1 KB, 3 linhas, 131 funções
- O que faz: "Restaurador Universal" — telas/seções: ♻️ Restaurador Universal v21/11-A · O que eu reconheci — botões: 📂 Escolher backups · ⬇ Baixar tudo (.zip com as pastas) · 🤖 Mandar tudo para a IA (conversa) · ⬇ · 📋 Copiar o código · ⛶ Tela cheia · 📋 Copiar · ✕ Fechar
- Usa: 📝 Word, 🗜 ZIP, ☁️ Banco online, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).

### restaurar

**client/public/ferramentas/mini-juridico/js/56-restaurar.js** — 5.1 KB, 55 linhas, 4 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Algumas funções: lerArquivo, janela, st, abrirArquivo
- 🚨 Tem marca da Replit (pode parar fora de lá).

### rodar meu projeto juntar num html ai studio (2 versões)

**client/public/ferramentas/ai-studio/js/rodar-projeto.js** ⭐ mais completa — 27.2 KB, 261 linhas, 33 funções
- O que faz: "▶ Rodar meu projeto · 🧩 Juntar num HTML — AI Studio (04/12)"
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Algumas funções: toast, pausa, PC, termuxLigado, _pausa, _aviso, _grande, nomeProj, esc, b64u8, ler, cacaBug, doCacaBug, juntar, achar
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/rodar-projeto.js** — 27.2 KB, 261 linhas, 33 funções
- O que faz: "▶ Rodar meu projeto · 🧩 Juntar num HTML — AI Studio (04/12)"
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Algumas funções: toast, pausa, PC, termuxLigado, _pausa, _aviso, _grande, nomeProj, esc, b64u8, ler, cacaBug, doCacaBug, juntar, achar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### s n html body overscroll behavior none body font 15px system ui max width 820px margin auto padding 12px 16px 40px background f6f7f9 color 1d2330 n media prefers color scheme dark body background 0f141b color e6edf3 d background 18202b important tr background 1f2a1f important n d background fff border 1px solid ccd border radius 10px margin 8px padding 8px 10px summary cursor pointer small opacity n pre white space pre wrap overflow wrap anywhere font 13px system ui max height 60vh overflow auto tr background eef8ee border radius 8px padding 8px margin 8px white space normal n av color a16207 input width padding 9px border radius 8px border 1px solid ccd font size 15px n s d peça s em ordem cronológica d página s s n s n q oninput function var v q value tolowercase document queryselectorall d foreach function d var t d textcontent tolowercase d style display v t indexof v none if v t indexof v d open true n h escape cnj or base h escape processo cnj or base len ordem len paginas avis join cards nopen os path join saida processo organizado html w encoding utf write pag nprint npeças achadas em ordem nfor x in ordem print s 24s s fd x data x tipo x pg nif sem texto print atenção d página s sem texto foto escaneada len sem texto nprint ntirei d linha s de rodapé assinatura lista em o que saiu txt o texto do processo não foi cortado len saiu nprint pasta saida nprint processo organizado html abrir e ler com busca nprint para ia md levar para a ia resumir gastando pouco nprint texto limpo txt o processo inteiro limpo em ordem n n resumo com ia grátis nimport urllib request urllib error narq chave os path join os path expanduser sk chave ia ndef pedir chave n k os environ get sk chave ia strip n if not k and os path exists arq chave n k open arq chave encoding utf read strip n if k return k n print npara o resumo preciso de uma chave de ia grátis fica só neste computador em arq chave n print gemini aistudio google com groq console groq com openrouter openrouter ai ou escreva ollama n try n import tkinter as tk n from tkinter import simpledialog n r tk tk r withdraw r attributes topmost true n k simpledialog askstring chave da ia cole a chave gemini groq openrouter ou escreva ollama nfica só neste computador show or n r destroy n except exception n try k input cole a chave aqui e aperte enter ou só enter para pular strip n except exception k n if k n with open arq chave w encoding utf as f f write k n try os chmod arq chave 0o600 n except exception pass n return k ndef http url dados none cab none n req urllib request request url data json dumps dados encode if dados is not none else none headers dict content type application json cab or n with urllib request urlopen req timeout as r return json loads r read decode utf ndef escolher modelo lista prefs n for p in prefs n for m in lista n if p in m return m n return lista if lista else none ndef perguntar ia chave sistema texto n base os environ get sk ia base n if chave startswith aiza and not base n ms http https generativelanguage googleapis com v1beta models key chave get models n nomes m name replace models for m in ms if generatecontent in m get supportedgenerationmethods n mod os environ get sk modelo or escolher modelo n for n in nomes if flash in n and lite not in n or nomes flash n print gemini modelo mod n j http https generativelanguage googleapis com v1beta models mod generatecontent key chave n systeminstruction parts text sistema contents role user parts text texto n return join p get text for p in j candidates content parts n if not base n base https api groq com openai if chave startswith gsk else https openrouter ai api if chave startswith sk or else http localhost if chave lower ollama else https api openai com n cab if chave lower ollama else authorization bearer chave n mod os environ get sk modelo n if not mod n try nomes m id for m in http base models cab cab get data n except exception nomes n mod escolher modelo nomes free 70b versatile llama qwen gpt if openrouter in base else escolher modelo nomes 70b versatile llama qwen gpt n print base split modelo mod n j http base chat completions model mod messages role system content sistema role user content texto cab n return j choices message content nsistema você é assistente de um advogado brasileiro responda em português simples use só o material do processo enviado n não invente fatos datas números de processo nem jurisprudência cite a página entre colchetes ex p n se algo não estiver no material diga não consta no material npedido faça um resumo deste processo com estas partes n n em que pé está situação atual em ou frases n2 linha do tempo data o que aconteceu página n n última decisão e o que ela manda fazer n4 prazos e próximo passo possível deixe claro que o advogado deve conferir o prazo no sistema n n pontos de atenção o que pode dar problema n nmaterial n n nmaterial open os path join saida para ia md encoding utf read nlimpo open os path join saida texto limpo txt encoding utf read nif len material len limpo resumo body font 16px system ui max width 780px margin auto padding 14px 16px white space pre wrap h escape resumo do processo cnj or base n feito por ia a partir do pdf confira as páginas e os prazos no sistema n n resumo n print n n resumo n n print n resumo salvo em resumo ia md e resumo ia html n except urllib error httperror as e n corpo e read decode utf replace n print n a ia recusou str e code corpo n if e code in print a chave pode estar errada para trocar apague o arquivo arq chave e rode de novo n except exception as e n print n não consegui falar com a ia e n a organização ficou pronta o para ia md pode ser colado em qualquer ia nabrir pasta saida nprint pronto n desc escolha o pdf do processo organiza peças datas ordem cronológica limpeza e pede o resumo para uma ia grátis gemini groq openrouter ou ollama em que pé está linha do tempo com páginas última decisão prazos e pontos de atenção a chave é pedida vez e fica só no computador quando 11t20 00z id pr organizar processo nome organizar processo limpar ordem cronológica tipo py code arquivo organizar processo py n organizar processo limpar ordem cronológica escolha o pdf do processo ou vários pdfs docx txt separa cada peça descobre o tipo petição laudo decisão sentença e a data põe em ordem cronológica tira rodapés assinaturas links sem cortar o texto e copia o trecho decisivo de cada peça gera página com busca para ia md para a ia resumir gastando pouco n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport re json zipfile datetime html as h npypdf garantir pypdf narqs escolher escolha o processo um ou vários pdfs txt docx processo pdf txt docx todos varios true nif not arqs n cands sorted os path join down a for a in os listdir down if a lower endswith pdf key os path getmtime n if not cands print não achei pdf em down print pronto sys exit n arqs cands print usei o pdf mais novo arqs n ler páginas npaginas arq n texto nfor a in arqs n nome os path basename a n try n if a lower endswith pdf n r pypdf pdfreader a n for i p in enumerate r pages n paginas append arq nome n i texto p extract text or n print lido nome len r pages pág n elif a lower endswith docx n x zipfile zipfile a read word document xml decode utf replace n x re sub r n x x re sub r x n paginas append arq nome n texto h unescape x print lido nome n else n paginas append arq nome n texto open a encoding utf errors replace read print lido nome n except exception as e n print não consegui ler nome str e nif not paginas print nada para ler print pronto sys exit nsem texto p for p in paginas if len p texto strip and n max len paginas nsaiu ndef limpar t n fora n linhas n for l in t splitlines n s l strip n if any r match s for r in lixo or s in repet fora append s continue n linhas append l rstrip n t n join linhas n t re sub r w n w r t palavra quebrada no fim da linha n t re sub r else n lista append i i tipo tipo data dt quem quem pg pg texto limpo trecho trecho tipo limpo strip nordem sorted lista key lambda x x data or datetime datetime x i n salvar nbase os path splitext os path basename arqs nsaida os path join down base organizado os makedirs saida exist ok true nfd lambda d d strftime d m y if d else sem data nwith open os path join saida texto limpo txt w encoding utf as f n for x in ordem f write n n s s s n s fd x data x tipo x pg x texto nwith open os path join saida o que saiu txt w encoding utf as f n f write linhas tiradas rodapés assinaturas links cabeçalhos repetidos n n n join sorted set saiu nmd processo cnj or base índice cronológico n gerado sem ia os trechos abaixo são copiados do processo não são resumo para a ia resuma usando só este material e cite a página entre colchetes n data peça onde s s s fd x data x tipo x pg for x in ordem nfor x in ordem n if x trecho md s s s fd x data x tipo x pg x trecho nopen os path join saida para ia md w encoding utf write n join md ncards nfor x in ordem n cards append s s s s s s n fd x data h escape x tipo h escape x pg h escape x quem if x quem else n trecho decisivo copiado do processo s h escape x trecho replace n if x trecho else n h escape x texto navis d página s sem texto escaneadas foto precisam de ocr s len sem texto join s p d p arq p n for p in sem texto if sem texto else npag s n html body overscroll behavior none body font 15px system ui max width 820px margin auto padding 12px 16px 40px background f6f7f9 color 1d2330 n media prefers color scheme dark body background 0f141b color e6edf3 d background 18202b important tr background 1f2a1f important n d background fff border 1px solid ccd border radius 10px margin 8px padding 8px 10px summary cursor pointer small opacity n pre white space pre wrap overflow wrap anywhere font 13px system ui max height 60vh overflow auto tr background eef8ee border radius 8px padding 8px margin 8px white space normal n av color a16207 input width padding 9px border radius 8px border 1px solid ccd font size 15px n s d peça s em ordem cronológica d página s s n s n q oninput function var v q value tolowercase document queryselectorall d foreach function d var t d textcontent tolowercase d style display v t indexof v none if v t indexof v d open true n h escape cnj or base h escape processo cnj or base len ordem len paginas avis join cards nopen os path join saida processo organizado html w encoding utf write pag nprint npeças achadas em ordem nfor x in ordem print s 24s s fd x data x tipo x pg nif sem texto print atenção d página s sem texto foto escaneada len sem texto nprint ntirei d linha s de rodapé assinatura lista em o que saiu txt o texto do processo não foi cortado len saiu nprint pasta saida nprint processo organizado html abrir e ler com busca nprint para ia md levar para a ia resumir gastando pouco nprint texto limpo txt o processo inteiro limpo em ordem nabrir pasta saida nprint pronto n desc escolha o pdf do processo ou vários pdfs docx txt separa cada peça descobre o tipo petição laudo decisão sentença e a data põe em ordem cronológica tira rodapés assinaturas links sem cortar o texto e copia o trecho decisivo de cada peça gera página com busca para ia md para a ia resumir gastando pouco quando 10t22 00z onde ambos aceita pdf docx txt id pr verificar pc nome verificar o computador tipo py code arquivo verificar pc py n verificar o computador mostra se tem python node npm e git e o espaço livre não muda nada n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport platform nprint verificando o aparelho nprint sistema platform system platform release nprint pasta de downloads down nfor nome cmd in python python node node npm npm git git n cam shutil which cmd or shutil which py if cmd python else none n if not cam n print falta nome continue n try n v subprocess run cam version capture output true text true timeout shell false stdout strip or n except exception as e n v achei mas não respondeu str e n print ok nome ljust v splitlines if v else ntry n t u l shutil disk usage casa n print espaço livre 1f gb de 1f gb l 1e9 t 1e9 nexcept exception pass nprint no que falta dá para instalar de graça nprint node para converter projetos da replit https nodejs org nprint git https git scm com nprint pronto n desc mostra se tem python node npm e git e o espaço livre não muda nada quando 10t22 00z onde pc aceita id pr raio x projeto nome raio x do projeto rotas pontes plano tipo py code arquivo raio x projeto py n raio x do projeto rotas pontes plano escolha o zip da replit mostra as telas o que o app chama no servidor o que está quebrado as pontes para ia modelos antigos e se o plano manual da replit confere com o código gera raio x md para levar à ia n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport re zipfile glob ntexto ts tsx js jsx mjs cjs py md json html htm txt vue npular re compile r node modules dist build git cache next coverage attached assets ndef pegar projeto titulo n escolhe o zip ou a pasta do projeto devolve nome caminho texto pasta ou none n z escolher titulo escolha o zip cancelar escolher pasta zip zip n pasta none n if not z n pasta escolher ou escolha a pasta do projeto pasta true n if not z and not pasta n zs sorted glob glob os path join down zip key os path getmtime n if not zs print não achei zip em down print pronto sys exit n z zs print usei o zip mais novo z n arqs n if z n nome os path splitext os path basename z n with zipfile zipfile z as zz n ns n for n in zz namelist if not n endswith n raiz ns split if ns and all in n and n split ns split for n in ns else n for n in ns n c n len raiz n if c and c lower endswith texto and not pular search c n try arqs c zz read n decode utf replace n except exception pass n else n nome os path basename pasta rstrip n for r ds fs in os walk pasta n for f in fs n c os path relpath os path join r f pasta replace n if c lower endswith texto and not pular search c n try arqs c open os path join r f encoding utf errors replace read n except exception pass n print projeto nome len arqs arquivo s de código texto n return nome arqs z or pasta ndef linha de texto pos return texto count n pos n nimport json html as h nnome a origem pegar projeto raio x do projeto nehserv lambda c bool re search r server api backend functions c or c startswith server index and not c endswith tsx jsx md ncod c t for c t in a items if not c endswith md txt json html htm n telas rotas do app ntelas nfor c t in cod items n if ehserv c continue n for m in re finditer r bpath s s s s t n if not m group startswith api telas append m group c linha de t m start n chamadas do app ao servidor nre ch r fetch s r apirequest s get post put patch delete s s n r apirequest s r axios get post put patch delete s r querykey s s api nchamadas nfor c t in cod items n if ehserv c continue n for r in re ch n for m in re finditer r t chamadas append m group c linha de t m start n rotas do servidor e pontes o servidor chama outro site nservidor pontes nfor c t in cod items n defs m start m group upper m group for m in re finditer r b app router server api r get post put patch delete all s t n defs m start rota m group for m in re finditer r w route s t n for p met rota in defs servidor append met rota c linha de t p n for m in re finditer r https a za z0 d s t n url m group n if re search r localhost example com w3 org schema org github com issues blob url continue n if not re search r fetch axios request https get post url endpoint base t max m start m start re i continue n antes d for d in defs if d s h escape l if l startswith else s h escape l if l startswith else s h escape l for l in md if l nopen os path join saida raio x html w encoding utf write raio x s body font 15px system ui max width 760px margin auto padding 14px 16px overflow wrap anywhere h2 font size 17px margin top 20px border bottom 1px solid ccc s h escape nome corpo nprint nresumo nprint telas d chamadas d rotas no servidor d len set telas len chamadas len servidor nprint chamadas sem rota d pontes d modelos antigos d imports quebrados d len quebradas len pontes sum for m in modelos if m len quebrados nif planos print plano confere d de d itens sum for p in planos if p len planos nprint relatório em saida raio x html para ler raio x md para levar à ia nabrir pasta saida nprint pronto n desc escolha o zip da replit mostra as telas o que o app chama no servidor o que está quebrado as pontes para ia modelos antigos e se o plano manual da replit confere com o código gera raio x md para levar à ia quando 10t22 00z onde ambos aceita zip id pr pasta replit nome raio x da pasta da replit o que presta e o que é lixo tipo py code arquivo pasta replit py n raio x da pasta da replit o que presta e o que é lixo escolha a pasta ou o zip gigante que você baixou da replit mostra quanto é lixo node modules pythonlibs cache acha apks e scripts python que fazem apk as skills e a memória da ia replit md e junta numa linha do tempo todos os textos que você colou para a replit guarda só o essencial num zip pequeno não apaga nada n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport zipfile re datetime html as h nlixo re compile r node modules pythonlibs cache upm pycache npm venv venv site packages git dist build next gradle expo coverage nz escolher escolha o zip baixado da replit cancelar escolher a pasta zip zip npasta none if z else escolher escolha a pasta baixada da replit pasta true nif not z and not pasta n import glob n zs sorted glob glob os path join down zip key os path getmtime n if not zs print não achei zip em down print pronto sys exit n z zs print usei o zip mais novo z nitens caminho tamanho nif z n zz zipfile zipfile z nome os path splitext os path basename z n for i in zz infolist n if not i is dir itens append i filename i file size n ler lambda c zz read c nelse n nome os path basename pasta rstrip n for r ds fs in os walk pasta n rel os path relpath r pasta replace n if lixo search rel não entra nas pastas de lixo só soma o tamanho n tot n for r2 f2 in os walk r n for f in f2 n try tot os path getsize os path join r2 f n except oserror pass n itens append rel pasta inteira tot ds continue n for f in fs n c os path join r f n try itens append os path relpath c pasta replace os path getsize c n except oserror pass n ler lambda c open os path join pasta c rb read nprint arquivos len itens tamanho total 1f mb sum t for t in itens 1e6 ncat n lixo pode apagar o app baixa de novo lambda c lixo search c n apk exe achados lambda c c lower endswith apk aab exe msi n seus pedidos para a replit textos colados lambda c attached assets in c and c lower endswith txt md n imagens e arquivos que você mandou lambda c attached assets in c n skills instruções da ia lambda c skills in c lower or skill in c lower split n estado do agente da replit lambda c c startswith local agents replit agent or local state in c n manuais memória da ia md lambda c c lower endswith md or c split lower in replit md claude md gemini md agents md n scripts python lambda c c lower endswith py n voz tts lambda c re search r tts voz voice speech c re i n configuração do projeto lambda c c split in replit replit nix package json pyproject toml requirements txt vite config ts tsconfig json capacitor config json buildozer spec n código do app lambda c re search r tsx jsx mjs cjs html css json kt java xml gradle c re i n outros lambda c true ngrupos n for n in cat nfor c t in itens n for n f in cat n if f c grupos n append c t break n scripts que fazem apk nfazapk nfor c t in grupos scripts python n try n s ler c decode utf replace n if re search r apksigner zipalign aapt keystore buildozer androidmanifest apk b jarsigner p4a python for android s re i fazapk append c n except exception pass n linha do tempo dos pedidos o nome tem a hora pasted npedidos nfor c t in grupos seus pedidos para a replit textos colados n m re search r d c n quando datetime datetime fromtimestamp int m group if m else none n try txt ler c decode utf replace n except exception txt n pedidos append quando c txt npedidos sort key lambda x x or datetime datetime x n salvar nsaida os path join down nome raio x replit os makedirs saida exist ok true nmb lambda l sum t for t in l 1e6 nwith open os path join saida pedidos replit md w encoding utf as f n f write o que você pediu para a replit em ordem n n n for q c txt in pedidos f write s s n n s n n q strftime d m y h m if q else sem data c split txt strip nlevar apk exe achados seus pedidos para a replit textos colados skills instruções da ia estado do agente da replit n manuais memória da ia md scripts python voz tts configuração do projeto código do app imagens e arquivos que você mandou ness os path join saida nome essencial zip n pulados nwith zipfile zipfile ess w zipfile zip deflated as out n for g in levar n for c t in grupos g n if c endswith pasta inteira continue n if t 25e6 and not c lower endswith apk exe pulados continue n try out writestr c ler c n n except exception pulados nlinhas nfor g in cat n l grupos g n if not l continue n linhas append s d arquivo s 1f mb h escape g len l mb l n mostrar sorted l key lambda x x if g startswith else l n linhas append join s 0f kb s h escape c t faz apk if c in fazapk else for c t in mostrar if len l len mostrar else npag raio x da pasta n html body overscroll behavior none body font 15px system ui max width 860px margin auto padding 12px 16px 40px overflow wrap anywhere h2 font size 16px margin top 20px small opacity font weight normal li font size 13px n raio x da pasta s 1f mb no total 1f mb é lixo pacotes que o app baixa de novo n s tem só o que importa d arquivos pedidos replit md tem os d textos que você colou para a replit em ordem de data s n h escape nome sum t for t in itens 1e6 mb grupos cat h escape os path basename ess n len pedidos join linhas nopen os path join saida raio x pasta html w encoding utf write pag nprint no que tem na pasta nfor g in cat n if grupos g print 48s 5d arq 1f mb g len grupos g mb grupos g nif fazapk print n scripts que fazem apk fazapk sep n nif grupos apk exe achados print n apk exe dentro da pasta s 0f kb c t for c t in grupos apk exe achados sep n nprint nguardei só o essencial em ess d arquivos s n d grandes demais ficaram de fora pulados if pulados else nprint nada foi apagado a pasta original está intacta nabrir pasta saida nprint pronto n desc escolha a pasta ou o zip gigante que você baixou da replit mostra quanto é lixo node modules pythonlibs cache acha apks e scripts python que fazem apk as skills e a memória da ia replit md e junta numa linha do tempo todos os textos que você colou para a replit guarda só o essencial num zip pequeno não apaga nada quando 10t22 00z onde ambos aceita zip id pr trocar gemini nome trocar o gemini antigo tipo py code arquivo trocar gemini py n trocar o gemini antigo faz uma cópia do projeto trocando modelos velhos gemini pro pelo novo avisa se usa o sdk antigo o original fica intacto n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport re zipfile glob ntexto ts tsx js jsx mjs cjs py md json html htm txt vue npular re compile r node modules dist build git cache next coverage attached assets ndef pegar projeto titulo n escolhe o zip ou a pasta do projeto devolve nome caminho texto pasta ou none n z escolher titulo escolha o zip cancelar escolher pasta zip zip n pasta none n if not z n pasta escolher ou escolha a pasta do projeto pasta true n if not z and not pasta n zs sorted glob glob os path join down zip key os path getmtime n if not zs print não achei zip em down print pronto sys exit n z zs print usei o zip mais novo z n arqs n if z n nome os path splitext os path basename z n with zipfile zipfile z as zz n ns n for n in zz namelist if not n endswith n raiz ns split if ns and all in n and n split ns split for n in ns else n for n in ns n c n len raiz n if c and c lower endswith texto and not pular search c n try arqs c zz read n decode utf replace n except exception pass n else n nome os path basename pasta rstrip n for r ds fs in os walk pasta n for f in fs n c os path relpath os path join r f pasta replace n if c lower endswith texto and not pular search c n try arqs c open os path join r f encoding utf errors replace read n except exception pass n print projeto nome len arqs arquivo s de código texto n return nome arqs z or pasta ndef linha de texto pos return texto count n pos n nnovo gemini flash cmd return subprocess run cmd cwd raiz shell true returncode nif roda npm install no audit no fund print no npm install deu erro veja acima print pronto sys exit n o build da replit às vezes dá erro só na parte do servidor a pasta das telas sai mesmo assim nif build in scripts roda npm run build nelse roda npx yes vite build ncands d for d in os path join raiz dist public os path join raiz dist os path join raiz client dist os path join raiz build if os path exists os path join d index html nif not cands print nnão saiu a pasta com index html o erro está acima print pronto sys exit ndestino os path join down nome html nif os path exists destino shutil rmtree destino nshutil copytree cands destino nprint npronto versão html em destino nprint lembrete o que vinha do servidor da replit banco login api não vem junto nabrir pasta destino nprint pronto n desc escolha o zip da replit ele instala monta e entrega a pasta em html precisa do node quando 10t22 00z onde pc aceita id pr organizar downloads nome organizar a pasta downloads tipo py code arquivo organizar downloads py n organizar a pasta downloads separa os arquivos em pastas pdfs imagens documentos não apaga nada e dá para desfazer n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport json ngrupos n pdfs pdf imagens jpg jpeg png gif webp heic bmp svg n documentos doc docx odt rtf txt md planilhas xls xlsx ods csv n compactados zip rar 7z tar gz programas exe msi apk bat n audio e video mp3 ogg opus m4a wav mp4 mkv webm mov n paginas e codigo html htm js css json py ts tsx n npula crdownload part tmp download npasta escolher qual pasta organizar cancelar downloads pasta true or down nprint organizando pasta nlog n nfor nome in sorted os listdir pasta n cam os path join pasta nome n if not os path isfile cam or nome startswith organizador or nome lower endswith pula continue n ext os path splitext nome lower n grupo next g for g e in grupos items if ext and ext in e split outros n dest dir os path join pasta grupo os makedirs dest dir exist ok true n dest os path join dest dir nome i n while os path exists dest n b e os path splitext nome dest os path join dest dir s d s b i e i n shutil move cam dest log append cam dest n n print grupo os path basename dest nwith open os path join pasta organizador log json w encoding utf as f n json dump log f ensure ascii false indent nprint n d arquivo s guardados em pastas nada foi apagado n nprint para voltar como estava receita desfazer organização nabrir pasta pasta nprint pronto n desc separa os arquivos em pastas pdfs imagens documentos não apaga nada e dá para desfazer quando 10t22 00z onde pc aceita id pr desfazer organizar nome desfazer organização tipo py code arquivo desfazer organizar py n desfazer organização volta os arquivos para onde estavam antes do organizar n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport json npasta escolher qual pasta voltar como era cancelar downloads pasta true or down narq os path join pasta organizador log json nif not os path exists arq n print não achei o registro da organização nesta pasta pasta print pronto sys exit nlog json load open arq encoding utf n nfor orig dest in reversed log n if os path exists dest and not os path exists orig n shutil move dest orig n nfor g in set os path dirname d for d in log n try os rmdir g n except oserror pass nos rename arq arq usado nprint d arquivo s voltaram para o lugar n nprint pronto n desc volta os arquivos para onde estavam antes do organizar quando 10t22 00z onde pc aceita id pr achar repetidos nome achar arquivos repetidos tipo py code arquivo achar repetidos py n achar arquivos repetidos lista os arquivos iguais e quanto espaço dá para liberar não apaga nada n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport hashlib npasta escolher em qual pasta procurar repetidos cancelar downloads pasta true or down nprint procurando repetidos em pasta não apago nada npor tam nfor raiz dirs arqs in os walk pasta n dirs d for d in dirs if not d startswith n for a in arqs n c os path join raiz a n try por tam setdefault os path getsize c append c n except oserror pass ngrupos nfor tam lista in por tam items n if len lista ngrupos sort key lambda x x len x ntotal sum t len g for t g in grupos nlinhas repetidos em s dá para liberar 1f mb pasta total 1e6 nfor t g in grupos n linhas append 2f mb x d t 1e6 len g n linhas c for c in g linhas append nrel os path join pasta repetidos txt nopen rel w encoding utf write n join linhas nprint n join linhas nprint d grupo s de repetidos lista completa em s len grupos rel nprint pronto n desc lista os arquivos iguais e quanto espaço dá para liberar não apaga nada quando 10t22 00z onde ambos aceita id pr juntar pdfs nome juntar pdfs tipo py code arquivo juntar pdfs py n juntar pdfs escolha vários pdfs e eles viram um só na ordem do nome n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport datetime npypdf garantir pypdf narqs escolher escolha os pdfs para juntar na ordem do nome pdf pdf varios true nif not arqs n pj os path join down juntar n os makedirs pj exist ok true n arqs os path join pj a for a in os listdir pj if a lower endswith pdf n if not arqs n print ponha os pdfs na pasta pj e rode de novo print pronto sys exit narqs sorted arqs key lambda c os path basename c lower nw pypdf pdfwriter pags nfor c in arqs n try n r pypdf pdfreader c n for p in r pages w add page p pags n print os path basename c d pág len r pages n except exception as e n print pulei os path basename c str e nsaida os path join os path dirname arqs juntado datetime datetime now strftime y m d h m pdf nwith open saida wb as f w write f nprint njuntei d arquivo s d página s s len arqs pags saida nabrir pasta os path dirname saida nprint pronto n desc escolha vários pdfs e eles viram um só na ordem do nome quando 10t22 00z onde ambos aceita pdf id pr pdf para texto nome pdf para texto tipo py code arquivo pdf para texto py n pdf para texto tira o texto do pdf e salva um txt do lado com o número de cada página n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n npypdf garantir pypdf narq escolher escolha o pdf pdf pdf nif not arq n pdfs sorted os path join down a for a in os listdir down if a lower endswith pdf key os path getmtime n if not pdfs print não achei pdf em down print pronto sys exit n arq pdfs print usei o pdf mais novo arq nr pypdf pdfreader arq partes vazias nfor i p in enumerate r pages n t p extract text or strip n if not t vazias n partes append p d n s i t nsaida os path splitext arq txt nopen saida w encoding utf write n n join partes nprint d página s s len r pages saida nif vazias print atenção d página s sem texto são foto escaneadas precisam de ocr vazias nprint pronto n desc tira o texto do pdf e salva um txt do lado com o número de cada página quando 10t22 00z onde ambos aceita pdf arrumar ferramentas versão pronta function var r id pr arrumar ferramentas nome arrumar ferramentas versão pronta tipo py onde ambos aceita zip desc projeto com muitas ferramentas html ou o que o montar criou tira as igualzinhas fica só a versão mais nova de cada tsx a b c a c dá o nome de dentro ao download e cria a pasta versao pronta limpa index com cartões ferramentas nada é apagado do projeto code arquivo arrumar ferramentas py n arrumar ferramentas versão pronta escolha o zip do projeto com muitas ferramentas html ou o que o montar criou tira as igualzinhas fica só a versão mais nova de cada tsx a b c a c dá o nome de dentro ao download e cria a pasta versao pronta limpa index com cartões ferramentas nada é apagado n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport re zipfile glob ntexto ts tsx js jsx mjs cjs py md json html htm txt vue npular re compile r node modules dist build git cache next coverage attached assets ndef pegar projeto titulo n escolhe o zip ou a pasta do projeto devolve nome caminho texto pasta ou none n z escolher titulo escolha o zip cancelar escolher pasta zip zip n pasta none n if not z n pasta escolher ou escolha a pasta do projeto pasta true n if not z and not pasta n zs sorted glob glob os path join down zip key os path getmtime n if not zs print não achei zip em down print pronto sys exit n z zs print usei o zip mais novo z n arqs n if z n nome os path splitext os path basename z n with zipfile zipfile z as zz n ns n for n in zz namelist if not n endswith n raiz ns split if ns and all in n and n split ns split for n in ns else n for n in ns n c n len raiz n if c and c lower endswith texto and not pular search c n try arqs c zz read n decode utf replace n except exception pass n else n nome os path basename pasta rstrip n for r ds fs in os walk pasta n for f in fs n c os path relpath os path join r f pasta replace n if c lower endswith texto and not pular search c n try arqs c open os path join r f encoding utf errors replace read n except exception pass n print projeto nome len arqs arquivo s de código texto n return nome arqs z or pasta ndef linha de texto pos return texto count n pos n nimport json hashlib html as h nnome a origem pegar projeto arrumar ferramentas versão pronta nmolde n n titulo (3 versões)

**client/public/ferramentas/ai-studio/js/receitas-prontas.js** ⭐ mais completa — 164.7 KB, 15 linhas, 5 funções
- O que faz: "%s '\n ' html,body{overscroll-behavior:none}body{font:15px/1.5 system-ui;max-width:820px;margin:0 auto;padding:12px 16px 40px;background:#f6f7f9;color:#1d2330}'\n '@media(prefers-color-scheme:dark){body{background:#0f141b;color:#e6edf3}.d{background:#18202b!important}.tr{background:#1f2a1f!important}}'\n '.d{background:#fff;border:1px solid #ccd;border-radius:10px;margin:8px 0;padding:8px 10px}summary{cursor:pointer}small{opacity:.7}'\n 'pre{white-space:pre-wrap;overflow-wrap:anywhere;font:13px/1.5 system-ui;max-height:60vh;overflow:auto}.tr{background:#eef8ee;border-radius:8px;padding:8px;margin:8px 0;white-space:normal}'\n '.av{color:#a16207}input{width:100%%;padding:9px;border-radius:8px;border:1px solid #ccd;font-size:15px} '\n ' 📂 %s %d peça(s) em ordem cronológica · %d página(s) %s'\n ' %s'\n ' q.oninput=function(){var v=q.value.toLowerCase();document.querySelectorAll(\".d\").forEach(function(d){var t=d.textContent.toLowerCase();d.style.display=!v||t.indexOf(v)>=0?\"\":\"none\";if(v&&t.indexOf(v)>=0)d.open=true})} ') % (\n H.escape(CNJ or base), H.escape(\"Processo \" + (CNJ or base)), len(ordem), len(paginas), avis, \"\".join(cards))\nopen(os.path.join(saida, \"PROCESSO-ORGANIZADO.html\"), \"w\", encoding=\"utf-8\").write(pag)\nprint(\"\\nPeças achadas (em ordem):\")\nfor x in ordem: print(\" %s %-24s %s\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"]))\nif sem_texto: print(\"Atenção: %d página(s) sem texto (foto/escaneada).\" % len(sem_texto))\nprint(\"\\nTirei %d linha(s) de rodapé/assinatura (lista em O-QUE-SAIU.txt). O texto do processo não foi cortado.\" % len(saiu))\nprint(\"Pasta:\", saida)\nprint(\" PROCESSO-ORGANIZADO.html -> abrir e ler (com busca)\")\nprint(\" PARA-IA.md -> levar para a IA resumir gastando pouco\")\nprint(\" TEXTO-LIMPO.txt -> o processo inteiro limpo, em ordem\")\n\n# ---------- 6. resumo com IA (grátis) ----------\nimport urllib.request, urllib.error\nARQ_CHAVE = os.path.join(os.path.expanduser(\"~\"), \".sk_chave_ia\")\ndef pedir_chave():\n k = os.environ.get(\"SK_CHAVE_IA\", \"\").strip()\n if not k and os.path.exists(ARQ_CHAVE):\n k = open(ARQ_CHAVE, encoding=\"utf-8\").read().strip()\n if k: return k\n print(\"\\nPara o RESUMO, preciso de uma chave de IA GRÁTIS (fica só neste computador, em\", ARQ_CHAVE + \").\")\n print(\" Gemini: aistudio.google.com · Groq: console.groq.com · OpenRouter: openrouter.ai · ou escreva ollama\")\n try:\n import tkinter as tk\n from tkinter import simpledialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n k = simpledialog.askstring(\"Chave da IA\", \"Cole a chave (Gemini, Groq, OpenRouter) ou escreva ollama.\\nFica só neste computador.\", show=\"*\") or \"\"\n r.destroy()\n except Exception:\n try: k = input(\"Cole a chave aqui e aperte Enter (ou só Enter para pular): \").strip()\n except Exception: k = \"\"\n if k:\n with open(ARQ_CHAVE, \"w\", encoding=\"utf-8\") as f: f.write(k)\n try: os.chmod(ARQ_CHAVE, 0o600)\n except Exception: pass\n return k\ndef http(url, dados=None, cab=None):\n req = urllib.request.Request(url, data=json.dumps(dados).encode() if dados is not None else None, headers=dict({\"Content-Type\": \"application/json\"}, **(cab or {})))\n with urllib.request.urlopen(req, timeout=180) as r: return json.loads(r.read().decode(\"utf-8\"))\ndef escolher_modelo(lista, prefs):\n for p in prefs:\n for m in lista:\n if p in m: return m\n return lista[0] if lista else None\ndef perguntar_ia(chave, sistema, texto):\n base = os.environ.get(\"SK_IA_BASE\")\n if chave.startswith(\"AIza\") and not base:\n ms = http(\"https://generativelanguage.googleapis.com/v1beta/models?key=\" + chave).get(\"models\", [])\n nomes = [m[\"name\"].replace(\"models/\", \"\") for m in ms if \"generateContent\" in m.get(\"supportedGenerationMethods\", [])]\n mod = os.environ.get(\"SK_MODELO\") or escolher_modelo([n for n in nomes if \"flash\" in n and \"lite\" not in n] or nomes, [\"flash\"])\n print(\"🤖 Gemini, modelo\", mod)\n j = http(\"https://generativelanguage.googleapis.com/v1beta/models/\" + mod + \":generateContent?key=\" + chave,\n {\"systemInstruction\": {\"parts\": [{\"text\": sistema}]}, \"contents\": [{\"role\": \"user\", \"parts\": [{\"text\": texto}]}]})\n return \"\".join(p.get(\"text\", \"\") for p in j[\"candidates\"][0][\"content\"][\"parts\"])\n if not base:\n base = \"https://api.groq.com/openai/v1\" if chave.startswith(\"gsk_\") else \"https://openrouter.ai/api/v1\" if chave.startswith(\"sk-or-\") else \"http://localhost:11434/v1\" if chave.lower() == \"ollama\" else \"https://api.openai.com/v1\"\n cab = {} if chave.lower() == \"ollama\" else {\"Authorization\": \"Bearer \" + chave}\n mod = os.environ.get(\"SK_MODELO\")\n if not mod:\n try: nomes = [m[\"id\"] for m in http(base + \"/models\", cab=cab).get(\"data\", [])]\n except Exception: nomes = []\n mod = escolher_modelo(nomes, [\":free\", \"70b\", \"versatile\", \"llama\", \"qwen\", \"gpt\"]) if \"openrouter\" in base else escolher_modelo(nomes, [\"70b\", \"versatile\", \"llama\", \"qwen\", \"gpt\"])\n print(\"🤖\", base.split(\"/\")[2], \"modelo\", mod)\n j = http(base + \"/chat/completions\", {\"model\": mod, \"messages\": [{\"role\": \"system\", \"content\": sistema}, {\"role\": \"user\", \"content\": texto}]}, cab)\n return j[\"choices\"][0][\"message\"][\"content\"]\nSISTEMA = (\"Você é assistente de um advogado brasileiro. Responda em português simples. Use SÓ o material do processo enviado — \"\n \"não invente fatos, datas, números de processo nem jurisprudência. Cite a página entre colchetes, ex.: [p.12]. \"\n \"Se algo não estiver no material, diga 'não consta no material'.\")\nPEDIDO = (\"Faça um RESUMO deste processo com estas partes:\\n\"\n \"1) EM QUE PÉ ESTÁ (situação atual, em 2 ou 3 frases)\\n2) LINHA DO TEMPO (data — o que aconteceu [página])\\n\"\n \"3) ÚLTIMA DECISÃO e o que ela manda fazer\\n4) PRAZOS E PRÓXIMO PASSO POSSÍVEL (deixe claro que o advogado deve conferir o prazo no sistema)\\n\"\n \"5) PONTOS DE ATENÇÃO (o que pode dar problema)\\n\\nMATERIAL:\\n\\n\")\nmaterial = open(os.path.join(saida, \"PARA-IA.md\"), encoding=\"utf-8\").read()\nlimpo = open(os.path.join(saida, \"TEXTO-LIMPO.txt\"), encoding=\"utf-8\").read()\nif len(material) + len(limpo) Resumo body{font:16px/1.6 system-ui;max-width:780px;margin:0 auto;padding:14px 16px;white-space:pre-wrap} ' + H.escape(\"Resumo do processo \" + (CNJ or base) + \"\\n(Feito por IA a partir do PDF — confira as páginas e os prazos no sistema.)\\n\\n\" + resumo))\n print(\"\\n\" + \"=\" * 60 + \"\\n\" + resumo + \"\\n\" + \"=\" * 60)\n print(\"\\n✅ Resumo salvo em RESUMO-IA.md e RESUMO-IA.html\")\n except urllib.error.HTTPError as e:\n corpo = e.read().decode(\"utf-8\", \"replace\")[:300]\n print(\"\\n❌ A IA recusou (\" + str(e.code) + \"):\", corpo)\n if e.code in (400, 401, 403): print(\" A chave pode estar errada. Para trocar, apague o arquivo\", ARQ_CHAVE, \"e rode de novo.\")\n except Exception as e:\n print(\"\\n❌ Não consegui falar com a IA:\", e, \"\\n A organização ficou pronta; o PARA-IA.md pode ser colado em qualquer IA.\")\nabrir_pasta(saida)\nprint(\"PRONTO\")\n", "desc": "Escolha o PDF do processo: organiza (peças, datas, ordem cronológica, limpeza) e pede o RESUMO para uma IA grátis (Gemini, Groq, OpenRouter ou Ollama): em que pé está, linha do tempo com páginas, última decisão, prazos e pontos de atenção. A chave é pedida 1 vez e fica só no computador.", "quando": "2026-12-11T20:00:00Z"}, {"id": "pr-organizar_processo", "nome": "⚖️ Organizar processo (limpar + ordem cronológica)", "tipo": "py", "code": "# arquivo: organizar_processo.py\n# ⚖️ Organizar processo (limpar + ordem cronológica) — Escolha o PDF do processo (ou vários PDFs/.docx/.txt): separa cada peça, descobre o tipo (petição, laudo, decisão, sentença…) e a data, põe em ORDEM CRONOLÓGICA, tira rodapés/assinaturas/links sem cortar o texto, e copia o trecho decisivo de cada peça. Gera página com busca + PARA-IA.md (para a IA resumir gastando pouco).\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport re, json, zipfile, datetime, html as H\npypdf = garantir(\"pypdf\")\narqs = escolher(\"Escolha o processo (um ou vários PDFs, .txt, .docx)\", [(\"Processo\", \"*.pdf *.txt *.docx\"), (\"Todos\", \"*.*\")], varios=True)\nif not arqs:\n cands = sorted([os.path.join(DOWN, a) for a in os.listdir(DOWN) if a.lower().endswith(\".pdf\")], key=os.path.getmtime)\n if not cands: print(\"Não achei PDF em\", DOWN); print(\"PRONTO\"); sys.exit()\n arqs = [cands[-1]]; print(\"Usei o PDF mais novo:\", arqs[0])\n# ---------- 1. ler páginas ----------\npaginas = [] # {arq, n, texto}\nfor a in arqs:\n nome = os.path.basename(a)\n try:\n if a.lower().endswith(\".pdf\"):\n r = pypdf.PdfReader(a)\n for i, p in enumerate(r.pages, 1):\n paginas.append({\"arq\": nome, \"n\": i, \"texto\": p.extract_text() or \"\"})\n print(\" lido:\", nome, \"-\", len(r.pages), \"pág.\")\n elif a.lower().endswith(\".docx\"):\n x = zipfile.ZipFile(a).read(\"word/document.xml\").decode(\"utf-8\", \"replace\")\n x = re.sub(r\" \", \"\\n\", x); x = re.sub(r\" ]+>\", \"\", x)\n paginas.append({\"arq\": nome, \"n\": 1, \"texto\": H.unescape(x)}); print(\" lido:\", nome)\n else:\n paginas.append({\"arq\": nome, \"n\": 1, \"texto\": open(a, encoding=\"utf-8\", errors=\"replace\").read()}); print(\" lido:\", nome)\n except Exception as e:\n print(\" ! não consegui ler\", nome, \"-\", str(e)[:80])\nif not paginas: print(\"Nada para ler.\"); print(\"PRONTO\"); sys.exit()\nsem_texto = [p for p in paginas if len(p[\"texto\"].strip()) = 5 and n >= max(3, len(paginas) * 0.4)}\nsaiu = []\ndef limpar(t):\n fora = []\n linhas = []\n for l in t.splitlines():\n s = l.strip()\n if any(r.match(s) for r in LIXO) or s in repet: fora.append(s); continue\n linhas.append(l.rstrip())\n t = \"\\n\".join(linhas)\n t = re.sub(r\"(\\w)-\\n(\\w)\", r\"\\1\\2\", t) # palavra quebrada no fim da linha\n t = re.sub(r\"(? 1 else \"\")\n lista.append({\"i\": i, \"tipo\": tipo, \"data\": dt, \"quem\": quem, \"pg\": pg, \"texto\": limpo, \"trecho\": trecho(tipo, limpo).strip()})\nordem = sorted(lista, key=lambda x: (x[\"data\"] or datetime.datetime(9999, 1, 1), x[\"i\"]))\n# ---------- 5. salvar ----------\nbase = os.path.splitext(os.path.basename(arqs[0]))[0]\nsaida = os.path.join(DOWN, base + \"-organizado\"); os.makedirs(saida, exist_ok=True)\nfd = lambda d: d.strftime(\"%d/%m/%Y\") if d else \"sem data\"\nwith open(os.path.join(saida, \"TEXTO-LIMPO.txt\"), \"w\", encoding=\"utf-8\") as f:\n for x in ordem: f.write(\"\\n\\n==== %s — %s — %s ====\\n%s\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"], x[\"texto\"]))\nwith open(os.path.join(saida, \"O-QUE-SAIU.txt\"), \"w\", encoding=\"utf-8\") as f:\n f.write(\"Linhas tiradas (rodapés, assinaturas, links, cabeçalhos repetidos):\\n\\n\" + \"\\n\".join(sorted(set(saiu))))\nmd = [\"# Processo \" + (CNJ or base) + \" — índice cronológico\", \"\",\n \"Gerado sem IA. Os trechos abaixo são COPIADOS do processo (não são resumo). Para a IA: resuma usando só este material e cite a página entre colchetes.\", \"\",\n \"| Data | Peça | Onde |\", \"|---|---|---|\"] + [\"| %s | %s | %s |\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"]) for x in ordem] + [\"\"]\nfor x in ordem:\n if x[\"trecho\"]: md += [\"## %s — %s [%s]\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"]), x[\"trecho\"], \"\"]\nopen(os.path.join(saida, \"PARA-IA.md\"), \"w\", encoding=\"utf-8\").write(\"\\n\".join(md))\ncards = []\nfor x in ordem:\n cards.append(' %s · %s %s%s %s %s ' % (\n fd(x[\"data\"]), H.escape(x[\"tipo\"]), H.escape(x[\"pg\"]), (\" · \" + H.escape(x[\"quem\"][:50])) if x[\"quem\"] else \"\",\n (' Trecho decisivo (copiado do processo): %s ' % H.escape(x[\"trecho\"]).replace(\"\\n\", \" \")) if x[\"trecho\"] else \"\",\n H.escape(x[\"texto\"])))\navis = (' ⚠️ %d página(s) sem texto (escaneadas/foto) — precisam de OCR: %s ' % (len(sem_texto), \", \".join(\"%s p.%d\" % (p[\"arq\"], p[\"n\"]) for p in sem_texto[:30]))) if sem_texto else \"\"\npag = (' %s '\n ' html,body{overscroll-behavior:none}body{font:15px/1.5 system-ui;max-width:820px;margin:0 auto;padding:12px 16px 40px;background:#f6f7f9;color:#1d2330}'\n '@media(prefers-color-scheme:dark){body{background:#0f141b;color:#e6edf3}.d{background:#18202b!important}.tr{background:#1f2a1f!important}}'\n '.d{background:#fff;border:1px solid #ccd;border-radius:10px;margin:8px 0;padding:8px 10px}summary{cursor:pointer}small{opacity:.7}'\n 'pre{white-space:pre-wrap;overflow-wrap:anywhere;font:13px/1.5 system-ui;max-height:60vh;overflow:auto}.tr{background:#eef8ee;border-radius:8px;padding:8px;margin:8px 0;white-space:normal}'\n '.av{color:#a16207}input{width:100%%;padding:9px;border-radius:8px;border:1px solid #ccd;font-size:15px} '\n ' 📂 %s %d peça(s) em ordem cronológica · %d página(s) %s'\n ' %s'\n ' q.oninput=function(){var v=q.value.toLowerCase();document.querySelectorAll(\".d\").forEach(function(d){var t=d.textContent.toLowerCase();d.style.display=!v||t.indexOf(v)>=0?\"\":\"none\";if(v&&t.indexOf(v)>=0)d.open=true})} ') % (\n H.escape(CNJ or base), H.escape(\"Processo \" + (CNJ or base)), len(ordem), len(paginas), avis, \"\".join(cards))\nopen(os.path.join(saida, \"PROCESSO-ORGANIZADO.html\"), \"w\", encoding=\"utf-8\").write(pag)\nprint(\"\\nPeças achadas (em ordem):\")\nfor x in ordem: print(\" %s %-24s %s\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"]))\nif sem_texto: print(\"Atenção: %d página(s) sem texto (foto/escaneada).\" % len(sem_texto))\nprint(\"\\nTirei %d linha(s) de rodapé/assinatura (lista em O-QUE-SAIU.txt). O texto do processo não foi cortado.\" % len(saiu))\nprint(\"Pasta:\", saida)\nprint(\" PROCESSO-ORGANIZADO.html -> abrir e ler (com busca)\")\nprint(\" PARA-IA.md -> levar para a IA resumir gastando pouco\")\nprint(\" TEXTO-LIMPO.txt -> o processo inteiro limpo, em ordem\")\nabrir_pasta(saida)\nprint(\"PRONTO\")\n", "desc": "Escolha o PDF do processo (ou vários PDFs/.docx/.txt): separa cada peça, descobre o tipo (petição, laudo, decisão, sentença…) e a data, põe em ORDEM CRONOLÓGICA, tira rodapés/assinaturas/links sem cortar o texto, e copia o trecho decisivo de cada peça. Gera página com busca + PARA-IA.md (para a IA resumir gastando pouco).", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ".pdf,.docx,.txt"}, {"id": "pr-verificar_pc", "nome": "🩺 Verificar o computador", "tipo": "py", "code": "# arquivo: verificar_pc.py\n# 🩺 Verificar o computador — Mostra se tem Python, Node, npm e Git, e o espaço livre. Não muda nada.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport platform\nprint(\"== Verificando o aparelho ==\")\nprint(\"Sistema:\", platform.system(), platform.release())\nprint(\"Pasta de downloads:\", DOWN)\nfor nome, cmd in [(\"Python\", \"python\"), (\"Node\", \"node\"), (\"npm\", \"npm\"), (\"Git\", \"git\")]:\n cam = shutil.which(cmd) or (shutil.which(\"py\") if cmd == \"python\" else None)\n if not cam:\n print(\" FALTA \", nome); continue\n try:\n v = subprocess.run([cam, \"--version\"], capture_output=True, text=True, timeout=20, shell=False).stdout.strip() or \"?\"\n except Exception as e:\n v = \"achei, mas não respondeu (\" + str(e)[:60] + \")\"\n print(\" OK \", nome.ljust(7), v.splitlines()[0] if v else \"\")\ntry:\n t, u, l = shutil.disk_usage(CASA)\n print(\"Espaço livre: %.1f GB de %.1f GB\" % (l / 1e9, t / 1e9))\nexcept Exception: pass\nprint(\"\\nO que FALTA dá para instalar de graça:\")\nprint(\" Node (para converter projetos da Replit): https://nodejs.org\")\nprint(\" Git: https://git-scm.com\")\nprint(\"PRONTO\")\n", "desc": "Mostra se tem Python, Node, npm e Git, e o espaço livre. Não muda nada.", "quando": "2026-12-10T22:50:00Z", "onde": "pc", "aceita": ""}, {"id": "pr-raio_x_projeto", "nome": "🔎 Raio-X do projeto (rotas, pontes, plano)", "tipo": "py", "code": "# arquivo: raio_x_projeto.py\n# 🔎 Raio-X do projeto (rotas, pontes, plano) — Escolha o .zip da Replit: mostra as telas, o que o app chama no servidor, o que está quebrado, as \"pontes\" para IA, modelos antigos e se o PLANO/manual da Replit confere com o código. Gera RAIO-X.md para levar à IA.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport re, zipfile, glob\nTEXTO = (\".ts\", \".tsx\", \".js\", \".jsx\", \".mjs\", \".cjs\", \".py\", \".md\", \".json\", \".html\", \".htm\", \".txt\", \".vue\")\nPULAR = re.compile(r\"(^|/)(node_modules|dist|build|\\.git|\\.cache|\\.next|coverage|attached_assets)(/|$)\")\ndef pegar_projeto(titulo):\n \"\"\"Escolhe o .zip (ou a pasta) do projeto. Devolve (nome, {caminho: texto}, pasta_ou_None).\"\"\"\n z = escolher(titulo + \" — escolha o .zip (Cancelar = escolher pasta)\", [(\"ZIP\", \"*.zip\")])\n pasta = None\n if not z:\n pasta = escolher(\"Ou escolha a PASTA do projeto\", pasta=True)\n if not z and not pasta:\n zs = sorted(glob.glob(os.path.join(DOWN, \"*.zip\")), key=os.path.getmtime)\n if not zs: print(\"Não achei .zip em\", DOWN); print(\"PRONTO\"); sys.exit()\n z = zs[-1]; print(\"Usei o .zip mais novo:\", z)\n arqs = {}\n if z:\n nome = os.path.splitext(os.path.basename(z))[0]\n with zipfile.ZipFile(z) as zz:\n ns = [n for n in zz.namelist() if not n.endswith(\"/\")]\n raiz = ns[0].split(\"/\")[0] + \"/\" if ns and all(\"/\" in n and n.split(\"/\")[0] == ns[0].split(\"/\")[0] for n in ns) else \"\"\n for n in ns:\n c = n[len(raiz):]\n if c and c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = zz.read(n).decode(\"utf-8\", \"replace\")\n except Exception: pass\n else:\n nome = os.path.basename(pasta.rstrip(\"/\\\\\"))\n for r, ds, fs in os.walk(pasta):\n for f in fs:\n c = os.path.relpath(os.path.join(r, f), pasta).replace(\"\\\\\", \"/\")\n if c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = open(os.path.join(r, f), encoding=\"utf-8\", errors=\"replace\").read()\n except Exception: pass\n print(\"Projeto:\", nome, \"-\", len(arqs), \"arquivo(s) de código/texto\")\n return nome, arqs, (z or pasta)\ndef linha_de(texto, pos): return texto.count(\"\\n\", 0, pos) + 1\n\nimport json, html as H\nnome, A, origem = pegar_projeto(\"Raio-X do projeto\")\nehServ = lambda c: bool(re.search(r\"(^|/)(server|api|backend|functions)/\", c)) or c.startswith((\"server.\", \"index.\")) and not c.endswith((\".tsx\", \".jsx\", \".md\"))\ncod = {c: t for c, t in A.items() if not c.endswith((\".md\", \".txt\", \".json\", \".html\", \".htm\"))}\n# 1) telas (rotas do app)\ntelas = []\nfor c, t in cod.items():\n if ehServ(c): continue\n for m in re.finditer(r\"\"\"\\bpath\\s*[:=]\\s*\\{?\\s*[\"'`](/[^\"'`\\s]*)[\"'`]\"\"\", t):\n if not m.group(1).startswith(\"/api\"): telas.append((m.group(1), c, linha_de(t, m.start())))\n# 2) chamadas do app ao servidor\nRE_CH = [r\"\"\"fetch\\(\\s*[`'\"](/[^`'\"?]*)\"\"\", r\"\"\"apiRequest\\(\\s*[\"'`](?:GET|POST|PUT|PATCH|DELETE)[\"'`]\\s*,\\s*[`'\"](/[^`'\"?]*)\"\"\",\n r\"\"\"apiRequest\\(\\s*[`'\"](/[^`'\"?]*)\"\"\", r\"\"\"axios\\.(?:get|post|put|patch|delete)\\(\\s*[`'\"](/[^`'\"?]*)\"\"\", r\"\"\"queryKey:\\s*\\[\\s*[`'\"](/api[^`'\"?]*)\"\"\"]\nchamadas = []\nfor c, t in cod.items():\n if ehServ(c): continue\n for r in RE_CH:\n for m in re.finditer(r, t): chamadas.append((m.group(1), c, linha_de(t, m.start())))\n# 3) rotas do servidor e \"pontes\" (o servidor chama outro site)\nservidor, pontes = [], []\nfor c, t in cod.items():\n defs = [(m.start(), m.group(1).upper(), m.group(2)) for m in re.finditer(r\"\"\"\\b(?:app|router|server|api|r)\\.(get|post|put|patch|delete|all)\\(\\s*[\"'`](/[^\"'`]*)\"\"\", t)]\n defs += [(m.start(), \"ROTA\", m.group(1)) for m in re.finditer(r\"\"\"@\\w+\\.route\\(\\s*[\"'](/[^\"']*)\"\"\", t)]\n for p, met, rota in defs: servidor.append((met, rota, c, linha_de(t, p)))\n for m in re.finditer(r\"\"\"https?://[A-Za-z0-9.\\-]+(?::\\d+)?(?:/[^\\s\"'`)<>]*)?\"\"\", t):\n url = m.group(0)\n if re.search(r\"(localhost|127\\.0\\.0\\.1|example\\.com|w3\\.org|schema\\.org|github\\.com/.+/(issues|blob))\", url): continue\n if not re.search(r\"(fetch|axios|request|https?\\.get|post|url|endpoint|base)\", t[max(0, m.start() - 160):m.start()], re.I): continue\n antes = [d for d in defs if d[0] %s \" % H.escape(l[3:]) if l.startswith(\"## \") else \" %s \" % H.escape(l[2:]) if l.startswith(\"# \") else \" %s \" % H.escape(l) for l in md if l)\nopen(os.path.join(saida, \"RAIO-X.html\"), \"w\", encoding=\"utf-8\").write(' Raio-X %s body{font:15px/1.5 system-ui;max-width:760px;margin:0 auto;padding:14px 16px;overflow-wrap:anywhere}h2{font-size:17px;margin-top:20px;border-bottom:1px solid #ccc} %s' % (H.escape(nome), corpo))\nprint(\"\\nResumo:\")\nprint(\" telas: %d | chamadas: %d | rotas no servidor: %d\" % (len(set(telas)), len(chamadas), len(servidor)))\nprint(\" ❌ chamadas sem rota: %d | 🌉 pontes: %d | ⚠️ modelos antigos: %d | ❌ imports quebrados: %d\" % (len(quebradas), len(pontes), sum(1 for m in modelos if m[1]), len(quebrados)))\nif planos: print(\" plano confere: %d de %d itens\" % (sum(1 for p in planos if p[3]), len(planos)))\nprint(\"Relatório em:\", saida, \"(RAIO-X.html para ler, RAIO-X.md para levar à IA)\")\nabrir_pasta(saida)\nprint(\"PRONTO\")\n", "desc": "Escolha o .zip da Replit: mostra as telas, o que o app chama no servidor, o que está quebrado, as \"pontes\" para IA, modelos antigos e se o PLANO/manual da Replit confere com o código. Gera RAIO-X.md para levar à IA.", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ".zip"}, {"id": "pr-pasta_replit", "nome": "🗂 Raio-X da pasta da Replit (o que presta e o que é lixo)", "tipo": "py", "code": "# arquivo: pasta_replit.py\n# 🗂 Raio-X da pasta da Replit (o que presta e o que é lixo) — Escolha a pasta ou o .zip gigante que você baixou da Replit: mostra quanto é lixo (node_modules, .pythonlibs, .cache…), acha APKs e scripts Python que fazem APK, as skills e a memória da IA (replit.md), e junta numa linha do tempo TODOS os textos que você colou para a Replit. Guarda só o essencial num .zip pequeno. Não apaga nada.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport zipfile, re, datetime, html as H\nLIXO = re.compile(r\"(^|/)(node_modules|\\.pythonlibs|\\.cache|\\.upm|__pycache__|\\.npm|\\.venv|venv|site-packages|\\.git|dist|build|\\.next|\\.gradle|\\.expo|coverage)(/|$)\")\nz = escolher(\"Escolha o .zip baixado da Replit (Cancelar = escolher a pasta)\", [(\"ZIP\", \"*.zip\")])\npasta = None if z else escolher(\"Escolha a PASTA baixada da Replit\", pasta=True)\nif not z and not pasta:\n import glob\n zs = sorted(glob.glob(os.path.join(DOWN, \"*.zip\")), key=os.path.getmtime)\n if not zs: print(\"Não achei .zip em\", DOWN); print(\"PRONTO\"); sys.exit()\n z = zs[-1]; print(\"Usei o .zip mais novo:\", z)\nitens = [] # (caminho, tamanho)\nif z:\n zz = zipfile.ZipFile(z); nome = os.path.splitext(os.path.basename(z))[0]\n for i in zz.infolist():\n if not i.is_dir(): itens.append((i.filename, i.file_size))\n ler = lambda c: zz.read(c)\nelse:\n nome = os.path.basename(pasta.rstrip(\"/\\\\\"))\n for r, ds, fs in os.walk(pasta):\n rel = os.path.relpath(r, pasta).replace(\"\\\\\", \"/\")\n if LIXO.search(rel + \"/\"): # não entra nas pastas de lixo, só soma o tamanho\n tot = 0\n for r2, _, f2 in os.walk(r):\n for f in f2:\n try: tot += os.path.getsize(os.path.join(r2, f))\n except OSError: pass\n itens.append((rel + \"/(pasta inteira)\", tot)); ds[:] = []; continue\n for f in fs:\n c = os.path.join(r, f)\n try: itens.append((os.path.relpath(c, pasta).replace(\"\\\\\", \"/\"), os.path.getsize(c)))\n except OSError: pass\n ler = lambda c: open(os.path.join(pasta, c), \"rb\").read()\nprint(\"Arquivos:\", len(itens), \"| tamanho total: %.1f MB\" % (sum(t for _, t in itens) / 1e6))\nCAT = [\n (\"🗑 Lixo (pode apagar — o app baixa de novo)\", lambda c: LIXO.search(c)),\n (\"📦 APK / EXE achados\", lambda c: c.lower().endswith((\".apk\", \".aab\", \".exe\", \".msi\"))),\n (\"💬 Seus pedidos para a Replit (textos colados)\", lambda c: \"attached_assets/\" in c and c.lower().endswith((\".txt\", \".md\"))),\n (\"🖼 Imagens e arquivos que você mandou\", lambda c: \"attached_assets/\" in c),\n (\"🧠 Skills (instruções da IA)\", lambda c: \"/skills/\" in \"/\" + c.lower() or \"skill\" in c.lower().split(\"/\")[-1]),\n (\"🤖 Estado do agente da Replit\", lambda c: c.startswith((\".local/\", \".agents/\", \".replit-agent\")) or \"/.local/state/\" in c),\n (\"📘 Manuais / memória da IA (.md)\", lambda c: c.lower().endswith(\".md\") or c.split(\"/\")[-1].lower() in (\"replit.md\", \"claude.md\", \"gemini.md\", \"agents.md\")),\n (\"🐍 Scripts Python\", lambda c: c.lower().endswith(\".py\")),\n (\"🗣 Voz / TTS\", lambda c: re.search(r\"tts|voz|voice|speech\", c, re.I)),\n (\"⚙️ Configuração do projeto\", lambda c: c.split(\"/\")[-1] in (\".replit\", \"replit.nix\", \"package.json\", \"pyproject.toml\", \"requirements.txt\", \"vite.config.ts\", \"tsconfig.json\", \"capacitor.config.json\", \"buildozer.spec\")),\n (\"💻 Código do app\", lambda c: re.search(r\"\\.(tsx?|jsx?|mjs|cjs|html?|css|json|kt|java|xml|gradle)$\", c, re.I)),\n (\"❔ Outros\", lambda c: True)]\ngrupos = {n: [] for n, _ in CAT}\nfor c, t in itens:\n for n, f in CAT:\n if f(c): grupos[n].append((c, t)); break\n# scripts que fazem APK\nfazApk = []\nfor c, t in grupos[\"🐍 Scripts Python\"]:\n try:\n s = ler(c).decode(\"utf-8\", \"replace\")\n if re.search(r\"apksigner|zipalign|aapt|keystore|buildozer|AndroidManifest|\\.apk\\b|jarsigner|p4a|python-for-android\", s, re.I): fazApk.append(c)\n except Exception: pass\n# linha do tempo dos pedidos (o nome tem a hora: Pasted-...-1733750000000_...)\npedidos = []\nfor c, t in grupos[\"💬 Seus pedidos para a Replit (textos colados)\"]:\n m = re.search(r\"(1[6-9]\\d{11})\", c)\n quando = datetime.datetime.fromtimestamp(int(m.group(1)) / 1000) if m else None\n try: txt = ler(c).decode(\"utf-8\", \"replace\")\n except Exception: txt = \"\"\n pedidos.append((quando, c, txt))\npedidos.sort(key=lambda x: (x[0] or datetime.datetime(1970, 1, 1), x[1]))\n# ---------- salvar ----------\nsaida = os.path.join(DOWN, nome + \"-raio-x-replit\"); os.makedirs(saida, exist_ok=True)\nmb = lambda l: sum(t for _, t in l) / 1e6\nwith open(os.path.join(saida, \"PEDIDOS-REPLIT.md\"), \"w\", encoding=\"utf-8\") as f:\n f.write(\"# O que você pediu para a Replit (em ordem)\\n\\n\")\n for q, c, txt in pedidos: f.write(\"## %s — %s\\n\\n%s\\n\\n\" % (q.strftime(\"%d/%m/%Y %H:%M\") if q else \"sem data\", c.split(\"/\")[-1], txt.strip()[:20000]))\nLEVAR = [\"📦 APK / EXE achados\", \"💬 Seus pedidos para a Replit (textos colados)\", \"🧠 Skills (instruções da IA)\", \"🤖 Estado do agente da Replit\",\n \"📘 Manuais / memória da IA (.md)\", \"🐍 Scripts Python\", \"🗣 Voz / TTS\", \"⚙️ Configuração do projeto\", \"💻 Código do app\", \"🖼 Imagens e arquivos que você mandou\"]\ness = os.path.join(saida, nome + \"-essencial.zip\"); n = 0; pulados = 0\nwith zipfile.ZipFile(ess, \"w\", zipfile.ZIP_DEFLATED) as out:\n for g in LEVAR:\n for c, t in grupos[g]:\n if c.endswith(\"(pasta inteira)\"): continue\n if t > 25e6 and not c.lower().endswith((\".apk\", \".exe\")): pulados += 1; continue\n try: out.writestr(c, ler(c)); n += 1\n except Exception: pulados += 1\nlinhas = []\nfor g, _ in CAT:\n l = grupos[g]\n if not l: continue\n linhas.append(\" %s %d arquivo(s) · %.1f MB \" % (H.escape(g), len(l), mb(l)))\n mostrar = sorted(l, key=lambda x: -x[1])[:60] if g.startswith(\"🗑\") else l[:200]\n linhas.append(\" \" + \"\".join(\" %s %.0f KB %s \" % (H.escape(c), t / 1024, \" 🔧 faz APK \" if c in fazApk else \"\") for c, t in mostrar) + (\" … \" if len(l) > len(mostrar) else \"\") + \" \")\npag = (' Raio-X da pasta '\n ' html,body{overscroll-behavior:none}body{font:15px/1.5 system-ui;max-width:860px;margin:0 auto;padding:12px 16px 40px;overflow-wrap:anywhere}h2{font-size:16px;margin-top:20px}small{opacity:.65;font-weight:normal}li{font-size:13px} '\n ' 🗂 Raio-X da pasta: %s %.1f MB no total · %.1f MB é lixo (pacotes que o app baixa de novo). '\n ' 📦 %s tem só o que importa (%d arquivos). 💬 PEDIDOS-REPLIT.md tem os %d textos que você colou para a Replit, em ordem de data. %s') % (\n H.escape(nome), sum(t for _, t in itens) / 1e6, mb(grupos[CAT[0][0]]), H.escape(os.path.basename(ess)), n, len(pedidos), \"\".join(linhas))\nopen(os.path.join(saida, \"RAIO-X-PASTA.html\"), \"w\", encoding=\"utf-8\").write(pag)\nprint(\"\\nO que tem na pasta:\")\nfor g, _ in CAT:\n if grupos[g]: print(\" %-48s %5d arq. %8.1f MB\" % (g, len(grupos[g]), mb(grupos[g])))\nif fazApk: print(\"\\n🔧 Scripts que fazem APK:\", *fazApk, sep=\"\\n \")\nif grupos[\"📦 APK / EXE achados\"]: print(\"\\n📦 APK/EXE dentro da pasta:\", *(\"%s (%.0f KB)\" % (c, t / 1024) for c, t in grupos[\"📦 APK / EXE achados\"]), sep=\"\\n \")\nprint(\"\\nGuardei só o essencial em:\", ess, \"(%d arquivos%s)\" % (n, \", %d grandes demais ficaram de fora\" % pulados if pulados else \"\"))\nprint(\"Nada foi apagado. A pasta original está intacta.\")\nabrir_pasta(saida)\nprint(\"PRONTO\")\n", "desc": "Escolha a pasta ou o .zip gigante que você baixou da Replit: mostra quanto é lixo (node_modules, .pythonlibs, .cache…), acha APKs e scripts Python que fazem APK, as skills e a memória da IA (replit.md), e junta numa linha do tempo TODOS os textos que você colou para a Replit. Guarda só o essencial num .zip pequeno. Não apaga nada.", "quando": "2026-12-10T22:40:00Z", "onde": "ambos", "aceita": ".zip"}, {"id": "pr-trocar_gemini", "nome": "🔁 Trocar o Gemini antigo", "tipo": "py", "code": "# arquivo: trocar_gemini.py\n# 🔁 Trocar o Gemini antigo — Faz uma CÓPIA do projeto trocando modelos velhos (gemini-pro, 1.5, 2.0…) pelo novo. Avisa se usa o SDK antigo. O original fica intacto.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport re, zipfile, glob\nTEXTO = (\".ts\", \".tsx\", \".js\", \".jsx\", \".mjs\", \".cjs\", \".py\", \".md\", \".json\", \".html\", \".htm\", \".txt\", \".vue\")\nPULAR = re.compile(r\"(^|/)(node_modules|dist|build|\\.git|\\.cache|\\.next|coverage|attached_assets)(/|$)\")\ndef pegar_projeto(titulo):\n \"\"\"Escolhe o .zip (ou a pasta) do projeto. Devolve (nome, {caminho: texto}, pasta_ou_None).\"\"\"\n z = escolher(titulo + \" — escolha o .zip (Cancelar = escolher pasta)\", [(\"ZIP\", \"*.zip\")])\n pasta = None\n if not z:\n pasta = escolher(\"Ou escolha a PASTA do projeto\", pasta=True)\n if not z and not pasta:\n zs = sorted(glob.glob(os.path.join(DOWN, \"*.zip\")), key=os.path.getmtime)\n if not zs: print(\"Não achei .zip em\", DOWN); print(\"PRONTO\"); sys.exit()\n z = zs[-1]; print(\"Usei o .zip mais novo:\", z)\n arqs = {}\n if z:\n nome = os.path.splitext(os.path.basename(z))[0]\n with zipfile.ZipFile(z) as zz:\n ns = [n for n in zz.namelist() if not n.endswith(\"/\")]\n raiz = ns[0].split(\"/\")[0] + \"/\" if ns and all(\"/\" in n and n.split(\"/\")[0] == ns[0].split(\"/\")[0] for n in ns) else \"\"\n for n in ns:\n c = n[len(raiz):]\n if c and c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = zz.read(n).decode(\"utf-8\", \"replace\")\n except Exception: pass\n else:\n nome = os.path.basename(pasta.rstrip(\"/\\\\\"))\n for r, ds, fs in os.walk(pasta):\n for f in fs:\n c = os.path.relpath(os.path.join(r, f), pasta).replace(\"\\\\\", \"/\")\n if c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = open(os.path.join(r, f), encoding=\"utf-8\", errors=\"replace\").read()\n except Exception: pass\n print(\"Projeto:\", nome, \"-\", len(arqs), \"arquivo(s) de código/texto\")\n return nome, arqs, (z or pasta)\ndef linha_de(texto, pos): return texto.count(\"\\n\", 0, pos) + 1\n\nNOVO = \"gemini-3.8-flash\" # >\", cmd); return subprocess.run(cmd, cwd=raiz, shell=True).returncode\nif roda(\"npm install --no-audit --no-fund\") != 0: print(\"\\nO npm install deu erro (veja acima).\"); print(\"PRONTO\"); sys.exit()\n# o build da Replit às vezes dá erro só na parte do servidor; a pasta das telas sai mesmo assim\nif \"build\" in scripts: roda(\"npm run build\")\nelse: roda(\"npx --yes vite build\")\ncands = [d for d in [os.path.join(raiz, \"dist\", \"public\"), os.path.join(raiz, \"dist\"), os.path.join(raiz, \"client\", \"dist\"), os.path.join(raiz, \"build\")] if os.path.exists(os.path.join(d, \"index.html\"))]\nif not cands: print(\"\\nNão saiu a pasta com index.html. O erro está acima.\"); print(\"PRONTO\"); sys.exit()\ndestino = os.path.join(DOWN, nome + \"-html\")\nif os.path.exists(destino): shutil.rmtree(destino)\nshutil.copytree(cands[0], destino)\nprint(\"\\nPronto! Versão HTML em:\", destino)\nprint(\"Lembrete: o que vinha do servidor da Replit (banco, login, /api) não vem junto.\")\nabrir_pasta(destino)\nprint(\"PRONTO\")\n", "desc": "Escolha o .zip da Replit: ele instala, monta e entrega a pasta em HTML. Precisa do Node.", "quando": "2026-12-10T22:50:00Z", "onde": "pc", "aceita": ""}, {"id": "pr-organizar_downloads", "nome": "🗂 Organizar a pasta Downloads", "tipo": "py", "code": "# arquivo: organizar_downloads.py\n# 🗂 Organizar a pasta Downloads — Separa os arquivos em pastas (PDFs, Imagens, Documentos…). Não apaga nada e dá para desfazer.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport json\nGRUPOS = {\n \"PDFs\": \".pdf\", \"Imagens\": \".jpg .jpeg .png .gif .webp .heic .bmp .svg\",\n \"Documentos\": \".doc .docx .odt .rtf .txt .md\", \"Planilhas\": \".xls .xlsx .ods .csv\",\n \"Compactados\": \".zip .rar .7z .tar .gz\", \"Programas\": \".exe .msi .apk .bat\",\n \"Audio e Video\": \".mp3 .ogg .opus .m4a .wav .mp4 .mkv .webm .mov\",\n \"Paginas e Codigo\": \".html .htm .js .css .json .py .ts .tsx\",\n}\nPULA = (\".crdownload\", \".part\", \".tmp\", \".download\")\npasta = escolher(\"Qual pasta organizar? (Cancelar = Downloads)\", pasta=True) or DOWN\nprint(\"Organizando:\", pasta)\nlog, n = [], 0\nfor nome in sorted(os.listdir(pasta)):\n cam = os.path.join(pasta, nome)\n if not os.path.isfile(cam) or nome.startswith(\"_organizador\") or nome.lower().endswith(PULA): continue\n ext = os.path.splitext(nome)[1].lower()\n grupo = next((g for g, e in GRUPOS.items() if ext and ext in e.split()), \"Outros\")\n dest_dir = os.path.join(pasta, grupo); os.makedirs(dest_dir, exist_ok=True)\n dest = os.path.join(dest_dir, nome); i = 2\n while os.path.exists(dest):\n b, e = os.path.splitext(nome); dest = os.path.join(dest_dir, \"%s (%d)%s\" % (b, i, e)); i += 1\n shutil.move(cam, dest); log.append([cam, dest]); n += 1\n print(\" ->\", grupo + \"/\", os.path.basename(dest))\nwith open(os.path.join(pasta, \"_organizador_log.json\"), \"w\", encoding=\"utf-8\") as f:\n json.dump(log, f, ensure_ascii=False, indent=1)\nprint(\"\\n%d arquivo(s) guardados em pastas. Nada foi apagado.\" % n)\nprint(\"Para voltar como estava: receita 'Desfazer organização'.\")\nabrir_pasta(pasta)\nprint(\"PRONTO\")\n", "desc": "Separa os arquivos em pastas (PDFs, Imagens, Documentos…). Não apaga nada e dá para desfazer.", "quando": "2026-12-10T22:50:00Z", "onde": "pc", "aceita": ""}, {"id": "pr-desfazer_organizar", "nome": "↩️ Desfazer organização", "tipo": "py", "code": "# arquivo: desfazer_organizar.py\n# ↩️ Desfazer organização — Volta os arquivos para onde estavam antes do \"Organizar\".\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport json\npasta = escolher(\"Qual pasta voltar como era? (Cancelar = Downloads)\", pasta=True) or DOWN\narq = os.path.join(pasta, \"_organizador_log.json\")\nif not os.path.exists(arq):\n print(\"Não achei o registro da organização nesta pasta:\", pasta); print(\"PRONTO\"); sys.exit()\nlog = json.load(open(arq, encoding=\"utf-8\")); n = 0\nfor orig, dest in reversed(log):\n if os.path.exists(dest) and not os.path.exists(orig):\n shutil.move(dest, orig); n += 1\nfor g in set(os.path.dirname(d) for _, d in log):\n try: os.rmdir(g)\n except OSError: pass\nos.rename(arq, arq + \".usado\")\nprint(\"%d arquivo(s) voltaram para o lugar.\" % n)\nprint(\"PRONTO\")\n", "desc": "Volta os arquivos para onde estavam antes do \"Organizar\".", "quando": "2026-12-10T22:50:00Z", "onde": "pc", "aceita": ""}, {"id": "pr-achar_repetidos", "nome": "👯 Achar arquivos repetidos", "tipo": "py", "code": "# arquivo: achar_repetidos.py\n# 👯 Achar arquivos repetidos — Lista os arquivos iguais e quanto espaço dá para liberar. Não apaga nada.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport hashlib\npasta = escolher(\"Em qual pasta procurar repetidos? (Cancelar = Downloads)\", pasta=True) or DOWN\nprint(\"Procurando repetidos em:\", pasta, \"(não apago nada)\")\npor_tam = {}\nfor raiz, dirs, arqs in os.walk(pasta):\n dirs[:] = [d for d in dirs if not d.startswith(\".\")]\n for a in arqs:\n c = os.path.join(raiz, a)\n try: por_tam.setdefault(os.path.getsize(c), []).append(c)\n except OSError: pass\ngrupos = []\nfor tam, lista in por_tam.items():\n if len(lista) 1]\ngrupos.sort(key=lambda x: -x[0] * (len(x[1]) - 1))\ntotal = sum(t * (len(g) - 1) for t, g in grupos)\nlinhas = [\"REPETIDOS em %s — dá para liberar %.1f MB\" % (pasta, total / 1e6), \"\"]\nfor t, g in grupos:\n linhas.append(\"%.2f MB x%d:\" % (t / 1e6, len(g)))\n linhas += [\" \" + c for c in g]; linhas.append(\"\")\nrel = os.path.join(pasta, \"_repetidos.txt\")\nopen(rel, \"w\", encoding=\"utf-8\").write(\"\\n\".join(linhas))\nprint(\"\\n\".join(linhas[:40]))\nprint(\"%d grupo(s) de repetidos. Lista completa em: %s\" % (len(grupos), rel))\nprint(\"PRONTO\")\n", "desc": "Lista os arquivos iguais e quanto espaço dá para liberar. Não apaga nada.", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ""}, {"id": "pr-juntar_pdfs", "nome": "📎 Juntar PDFs", "tipo": "py", "code": "# arquivo: juntar_pdfs.py\n# 📎 Juntar PDFs — Escolha vários PDFs e eles viram um só (na ordem do nome).\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport datetime\npypdf = garantir(\"pypdf\")\narqs = escolher(\"Escolha os PDFs para juntar (na ordem do nome)\", [(\"PDF\", \"*.pdf\")], varios=True)\nif not arqs:\n pj = os.path.join(DOWN, \"Juntar\")\n os.makedirs(pj, exist_ok=True)\n arqs = [os.path.join(pj, a) for a in os.listdir(pj) if a.lower().endswith(\".pdf\")]\n if not arqs:\n print(\"Ponha os PDFs na pasta\", pj, \"e rode de novo.\"); print(\"PRONTO\"); sys.exit()\narqs = sorted(arqs, key=lambda c: os.path.basename(c).lower())\nw = pypdf.PdfWriter(); pags = 0\nfor c in arqs:\n try:\n r = pypdf.PdfReader(c)\n for p in r.pages: w.add_page(p); pags += 1\n print(\" +\", os.path.basename(c), \"(%d pág.)\" % len(r.pages))\n except Exception as e:\n print(\" ! pulei\", os.path.basename(c), \"-\", str(e)[:80])\nsaida = os.path.join(os.path.dirname(arqs[0]), \"juntado_\" + datetime.datetime.now().strftime(\"%Y%m%d_%H%M\") + \".pdf\")\nwith open(saida, \"wb\") as f: w.write(f)\nprint(\"\\nJuntei %d arquivo(s), %d página(s): %s\" % (len(arqs), pags, saida))\nabrir_pasta(os.path.dirname(saida))\nprint(\"PRONTO\")\n", "desc": "Escolha vários PDFs e eles viram um só (na ordem do nome).", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ".pdf"}, {"id": "pr-pdf_para_texto", "nome": "📄 PDF para texto", "tipo": "py", "code": "# arquivo: pdf_para_texto.py\n# 📄 PDF para texto — Tira o texto do PDF e salva um .txt do lado, com o número de cada página.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\npypdf = garantir(\"pypdf\")\narq = escolher(\"Escolha o PDF\", [(\"PDF\", \"*.pdf\")])\nif not arq:\n pdfs = sorted([os.path.join(DOWN, a) for a in os.listdir(DOWN) if a.lower().endswith(\".pdf\")], key=os.path.getmtime)\n if not pdfs: print(\"Não achei PDF em\", DOWN); print(\"PRONTO\"); sys.exit()\n arq = pdfs[-1]; print(\"Usei o PDF mais novo:\", arq)\nr = pypdf.PdfReader(arq); partes, vazias = [], 0\nfor i, p in enumerate(r.pages, 1):\n t = (p.extract_text() or \"\").strip()\n if not t: vazias += 1\n partes.append(\"[p. %d]\\n%s\" % (i, t))\nsaida = os.path.splitext(arq)[0] + \".txt\"\nopen(saida, \"w\", encoding=\"utf-8\").write(\"\\n\\n\".join(partes))\nprint(\"%d página(s) -> %s\" % (len(r.pages), saida))\nif vazias: print(\"Atenção: %d página(s) sem texto (são foto/escaneadas — precisam de OCR).\" % vazias)\nprint(\"PRONTO\")\n", "desc": "Tira o texto do PDF e salva um .txt do lado, com o número de cada página.", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ".pdf"}]; /* 15/12: 🧰 Arrumar ferramentas (versão pronta) */ (function(){var r={"id": "pr-arrumar_ferramentas", "nome": "🧰 Arrumar ferramentas (versão pronta)", "tipo": "py", "onde": "ambos", "aceita": ".zip", "desc": "Projeto com muitas ferramentas HTML (ou o que o 🧩 Montar criou): tira as igualzinhas, fica só a versão mais nova de cada (TSX A/B/C → a C), dá o nome de dentro ao \"download (3)\" e cria a pasta versao-pronta/ limpa: index com cartões + ferramentas/. Nada é apagado do projeto.", "code": "# arquivo: arrumar_ferramentas.py\n# 🧰 Arrumar ferramentas (versão pronta) — Escolha o .zip do projeto com muitas ferramentas HTML (ou o que o 🧩 Montar criou): tira as igualzinhas, fica só a versão mais nova de cada (TSX A/B/C → a C), dá o nome de dentro ao \"download (3)\" e cria a pasta versao-pronta/ limpa (index com cartões + ferramentas/). Nada é apagado.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport re, zipfile, glob\nTEXTO = (\".ts\", \".tsx\", \".js\", \".jsx\", \".mjs\", \".cjs\", \".py\", \".md\", \".json\", \".html\", \".htm\", \".txt\", \".vue\")\nPULAR = re.compile(r\"(^|/)(node_modules|dist|build|\\.git|\\.cache|\\.next|coverage|attached_assets)(/|$)\")\ndef pegar_projeto(titulo):\n \"\"\"Escolhe o .zip (ou a pasta) do projeto. Devolve (nome, {caminho: texto}, pasta_ou_None).\"\"\"\n z = escolher(titulo + \" — escolha o .zip (Cancelar = escolher pasta)\", [(\"ZIP\", \"*.zip\")])\n pasta = None\n if not z:\n pasta = escolher(\"Ou escolha a PASTA do projeto\", pasta=True)\n if not z and not pasta:\n zs = sorted(glob.glob(os.path.join(DOWN, \"*.zip\")), key=os.path.getmtime)\n if not zs: print(\"Não achei .zip em\", DOWN); print(\"PRONTO\"); sys.exit()\n z = zs[-1]; print(\"Usei o .zip mais novo:\", z)\n arqs = {}\n if z:\n nome = os.path.splitext(os.path.basename(z))[0]\n with zipfile.ZipFile(z) as zz:\n ns = [n for n in zz.namelist() if not n.endswith(\"/\")]\n raiz = ns[0].split(\"/\")[0] + \"/\" if ns and all(\"/\" in n and n.split(\"/\")[0] == ns[0].split(\"/\")[0] for n in ns) else \"\"\n for n in ns:\n c = n[len(raiz):]\n if c and c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = zz.read(n).decode(\"utf-8\", \"replace\")\n except Exception: pass\n else:\n nome = os.path.basename(pasta.rstrip(\"/\\\\\"))\n for r, ds, fs in os.walk(pasta):\n for f in fs:\n c = os.path.relpath(os.path.join(r, f), pasta).replace(\"\\\\\", \"/\")\n if c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = open(os.path.join(r, f), encoding=\"utf-8\", errors=\"replace\").read()\n except Exception: pass\n print(\"Projeto:\", nome, \"-\", len(arqs), \"arquivo(s) de código/texto\")\n return nome, arqs, (z or pasta)\ndef linha_de(texto, pos): return texto.count(\"\\n\", 0, pos) + 1\n\nimport json, hashlib, html as H\nnome, A, origem = pegar_projeto(\"Arrumar ferramentas (versão pronta)\")\nMOLDE = ' \\n \\n __TITULO__"
- Usa: 🤖 IA, 📝 Word, 🗜 ZIP, 🧮 Cálculo judicial, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: generativelanguage.googleapis.com, api.groq.com, openrouter.ai, api.openai.com, nodejs.org, git-scm.com, api.anthropic.com, cdnjs.cloudflare.com
- Algumas funções: esc, pintar, semChiclete, abrir, fechar
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/receitas-prontas.js** — 164.7 KB, 15 linhas, 5 funções
- O que faz: "%s '\n ' html,body{overscroll-behavior:none}body{font:15px/1.5 system-ui;max-width:820px;margin:0 auto;padding:12px 16px 40px;background:#f6f7f9;color:#1d2330}'\n '@media(prefers-color-scheme:dark){body{background:#0f141b;color:#e6edf3}.d{background:#18202b!important}.tr{background:#1f2a1f!important}}'\n '.d{background:#fff;border:1px solid #ccd;border-radius:10px;margin:8px 0;padding:8px 10px}summary{cursor:pointer}small{opacity:.7}'\n 'pre{white-space:pre-wrap;overflow-wrap:anywhere;font:13px/1.5 system-ui;max-height:60vh;overflow:auto}.tr{background:#eef8ee;border-radius:8px;padding:8px;margin:8px 0;white-space:normal}'\n '.av{color:#a16207}input{width:100%%;padding:9px;border-radius:8px;border:1px solid #ccd;font-size:15px} '\n ' 📂 %s %d peça(s) em ordem cronológica · %d página(s) %s'\n ' %s'\n ' q.oninput=function(){var v=q.value.toLowerCase();document.querySelectorAll(\".d\").forEach(function(d){var t=d.textContent.toLowerCase();d.style.display=!v||t.indexOf(v)>=0?\"\":\"none\";if(v&&t.indexOf(v)>=0)d.open=true})} ') % (\n H.escape(CNJ or base), H.escape(\"Processo \" + (CNJ or base)), len(ordem), len(paginas), avis, \"\".join(cards))\nopen(os.path.join(saida, \"PROCESSO-ORGANIZADO.html\"), \"w\", encoding=\"utf-8\").write(pag)\nprint(\"\\nPeças achadas (em ordem):\")\nfor x in ordem: print(\" %s %-24s %s\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"]))\nif sem_texto: print(\"Atenção: %d página(s) sem texto (foto/escaneada).\" % len(sem_texto))\nprint(\"\\nTirei %d linha(s) de rodapé/assinatura (lista em O-QUE-SAIU.txt). O texto do processo não foi cortado.\" % len(saiu))\nprint(\"Pasta:\", saida)\nprint(\" PROCESSO-ORGANIZADO.html -> abrir e ler (com busca)\")\nprint(\" PARA-IA.md -> levar para a IA resumir gastando pouco\")\nprint(\" TEXTO-LIMPO.txt -> o processo inteiro limpo, em ordem\")\n\n# ---------- 6. resumo com IA (grátis) ----------\nimport urllib.request, urllib.error\nARQ_CHAVE = os.path.join(os.path.expanduser(\"~\"), \".sk_chave_ia\")\ndef pedir_chave():\n k = os.environ.get(\"SK_CHAVE_IA\", \"\").strip()\n if not k and os.path.exists(ARQ_CHAVE):\n k = open(ARQ_CHAVE, encoding=\"utf-8\").read().strip()\n if k: return k\n print(\"\\nPara o RESUMO, preciso de uma chave de IA GRÁTIS (fica só neste computador, em\", ARQ_CHAVE + \").\")\n print(\" Gemini: aistudio.google.com · Groq: console.groq.com · OpenRouter: openrouter.ai · ou escreva ollama\")\n try:\n import tkinter as tk\n from tkinter import simpledialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n k = simpledialog.askstring(\"Chave da IA\", \"Cole a chave (Gemini, Groq, OpenRouter) ou escreva ollama.\\nFica só neste computador.\", show=\"*\") or \"\"\n r.destroy()\n except Exception:\n try: k = input(\"Cole a chave aqui e aperte Enter (ou só Enter para pular): \").strip()\n except Exception: k = \"\"\n if k:\n with open(ARQ_CHAVE, \"w\", encoding=\"utf-8\") as f: f.write(k)\n try: os.chmod(ARQ_CHAVE, 0o600)\n except Exception: pass\n return k\ndef http(url, dados=None, cab=None):\n req = urllib.request.Request(url, data=json.dumps(dados).encode() if dados is not None else None, headers=dict({\"Content-Type\": \"application/json\"}, **(cab or {})))\n with urllib.request.urlopen(req, timeout=180) as r: return json.loads(r.read().decode(\"utf-8\"))\ndef escolher_modelo(lista, prefs):\n for p in prefs:\n for m in lista:\n if p in m: return m\n return lista[0] if lista else None\ndef perguntar_ia(chave, sistema, texto):\n base = os.environ.get(\"SK_IA_BASE\")\n if chave.startswith(\"AIza\") and not base:\n ms = http(\"https://generativelanguage.googleapis.com/v1beta/models?key=\" + chave).get(\"models\", [])\n nomes = [m[\"name\"].replace(\"models/\", \"\") for m in ms if \"generateContent\" in m.get(\"supportedGenerationMethods\", [])]\n mod = os.environ.get(\"SK_MODELO\") or escolher_modelo([n for n in nomes if \"flash\" in n and \"lite\" not in n] or nomes, [\"flash\"])\n print(\"🤖 Gemini, modelo\", mod)\n j = http(\"https://generativelanguage.googleapis.com/v1beta/models/\" + mod + \":generateContent?key=\" + chave,\n {\"systemInstruction\": {\"parts\": [{\"text\": sistema}]}, \"contents\": [{\"role\": \"user\", \"parts\": [{\"text\": texto}]}]})\n return \"\".join(p.get(\"text\", \"\") for p in j[\"candidates\"][0][\"content\"][\"parts\"])\n if not base:\n base = \"https://api.groq.com/openai/v1\" if chave.startswith(\"gsk_\") else \"https://openrouter.ai/api/v1\" if chave.startswith(\"sk-or-\") else \"http://localhost:11434/v1\" if chave.lower() == \"ollama\" else \"https://api.openai.com/v1\"\n cab = {} if chave.lower() == \"ollama\" else {\"Authorization\": \"Bearer \" + chave}\n mod = os.environ.get(\"SK_MODELO\")\n if not mod:\n try: nomes = [m[\"id\"] for m in http(base + \"/models\", cab=cab).get(\"data\", [])]\n except Exception: nomes = []\n mod = escolher_modelo(nomes, [\":free\", \"70b\", \"versatile\", \"llama\", \"qwen\", \"gpt\"]) if \"openrouter\" in base else escolher_modelo(nomes, [\"70b\", \"versatile\", \"llama\", \"qwen\", \"gpt\"])\n print(\"🤖\", base.split(\"/\")[2], \"modelo\", mod)\n j = http(base + \"/chat/completions\", {\"model\": mod, \"messages\": [{\"role\": \"system\", \"content\": sistema}, {\"role\": \"user\", \"content\": texto}]}, cab)\n return j[\"choices\"][0][\"message\"][\"content\"]\nSISTEMA = (\"Você é assistente de um advogado brasileiro. Responda em português simples. Use SÓ o material do processo enviado — \"\n \"não invente fatos, datas, números de processo nem jurisprudência. Cite a página entre colchetes, ex.: [p.12]. \"\n \"Se algo não estiver no material, diga 'não consta no material'.\")\nPEDIDO = (\"Faça um RESUMO deste processo com estas partes:\\n\"\n \"1) EM QUE PÉ ESTÁ (situação atual, em 2 ou 3 frases)\\n2) LINHA DO TEMPO (data — o que aconteceu [página])\\n\"\n \"3) ÚLTIMA DECISÃO e o que ela manda fazer\\n4) PRAZOS E PRÓXIMO PASSO POSSÍVEL (deixe claro que o advogado deve conferir o prazo no sistema)\\n\"\n \"5) PONTOS DE ATENÇÃO (o que pode dar problema)\\n\\nMATERIAL:\\n\\n\")\nmaterial = open(os.path.join(saida, \"PARA-IA.md\"), encoding=\"utf-8\").read()\nlimpo = open(os.path.join(saida, \"TEXTO-LIMPO.txt\"), encoding=\"utf-8\").read()\nif len(material) + len(limpo) Resumo body{font:16px/1.6 system-ui;max-width:780px;margin:0 auto;padding:14px 16px;white-space:pre-wrap} ' + H.escape(\"Resumo do processo \" + (CNJ or base) + \"\\n(Feito por IA a partir do PDF — confira as páginas e os prazos no sistema.)\\n\\n\" + resumo))\n print(\"\\n\" + \"=\" * 60 + \"\\n\" + resumo + \"\\n\" + \"=\" * 60)\n print(\"\\n✅ Resumo salvo em RESUMO-IA.md e RESUMO-IA.html\")\n except urllib.error.HTTPError as e:\n corpo = e.read().decode(\"utf-8\", \"replace\")[:300]\n print(\"\\n❌ A IA recusou (\" + str(e.code) + \"):\", corpo)\n if e.code in (400, 401, 403): print(\" A chave pode estar errada. Para trocar, apague o arquivo\", ARQ_CHAVE, \"e rode de novo.\")\n except Exception as e:\n print(\"\\n❌ Não consegui falar com a IA:\", e, \"\\n A organização ficou pronta; o PARA-IA.md pode ser colado em qualquer IA.\")\nabrir_pasta(saida)\nprint(\"PRONTO\")\n", "desc": "Escolha o PDF do processo: organiza (peças, datas, ordem cronológica, limpeza) e pede o RESUMO para uma IA grátis (Gemini, Groq, OpenRouter ou Ollama): em que pé está, linha do tempo com páginas, última decisão, prazos e pontos de atenção. A chave é pedida 1 vez e fica só no computador.", "quando": "2026-12-11T20:00:00Z"}, {"id": "pr-organizar_processo", "nome": "⚖️ Organizar processo (limpar + ordem cronológica)", "tipo": "py", "code": "# arquivo: organizar_processo.py\n# ⚖️ Organizar processo (limpar + ordem cronológica) — Escolha o PDF do processo (ou vários PDFs/.docx/.txt): separa cada peça, descobre o tipo (petição, laudo, decisão, sentença…) e a data, põe em ORDEM CRONOLÓGICA, tira rodapés/assinaturas/links sem cortar o texto, e copia o trecho decisivo de cada peça. Gera página com busca + PARA-IA.md (para a IA resumir gastando pouco).\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport re, json, zipfile, datetime, html as H\npypdf = garantir(\"pypdf\")\narqs = escolher(\"Escolha o processo (um ou vários PDFs, .txt, .docx)\", [(\"Processo\", \"*.pdf *.txt *.docx\"), (\"Todos\", \"*.*\")], varios=True)\nif not arqs:\n cands = sorted([os.path.join(DOWN, a) for a in os.listdir(DOWN) if a.lower().endswith(\".pdf\")], key=os.path.getmtime)\n if not cands: print(\"Não achei PDF em\", DOWN); print(\"PRONTO\"); sys.exit()\n arqs = [cands[-1]]; print(\"Usei o PDF mais novo:\", arqs[0])\n# ---------- 1. ler páginas ----------\npaginas = [] # {arq, n, texto}\nfor a in arqs:\n nome = os.path.basename(a)\n try:\n if a.lower().endswith(\".pdf\"):\n r = pypdf.PdfReader(a)\n for i, p in enumerate(r.pages, 1):\n paginas.append({\"arq\": nome, \"n\": i, \"texto\": p.extract_text() or \"\"})\n print(\" lido:\", nome, \"-\", len(r.pages), \"pág.\")\n elif a.lower().endswith(\".docx\"):\n x = zipfile.ZipFile(a).read(\"word/document.xml\").decode(\"utf-8\", \"replace\")\n x = re.sub(r\" \", \"\\n\", x); x = re.sub(r\" ]+>\", \"\", x)\n paginas.append({\"arq\": nome, \"n\": 1, \"texto\": H.unescape(x)}); print(\" lido:\", nome)\n else:\n paginas.append({\"arq\": nome, \"n\": 1, \"texto\": open(a, encoding=\"utf-8\", errors=\"replace\").read()}); print(\" lido:\", nome)\n except Exception as e:\n print(\" ! não consegui ler\", nome, \"-\", str(e)[:80])\nif not paginas: print(\"Nada para ler.\"); print(\"PRONTO\"); sys.exit()\nsem_texto = [p for p in paginas if len(p[\"texto\"].strip()) = 5 and n >= max(3, len(paginas) * 0.4)}\nsaiu = []\ndef limpar(t):\n fora = []\n linhas = []\n for l in t.splitlines():\n s = l.strip()\n if any(r.match(s) for r in LIXO) or s in repet: fora.append(s); continue\n linhas.append(l.rstrip())\n t = \"\\n\".join(linhas)\n t = re.sub(r\"(\\w)-\\n(\\w)\", r\"\\1\\2\", t) # palavra quebrada no fim da linha\n t = re.sub(r\"(? 1 else \"\")\n lista.append({\"i\": i, \"tipo\": tipo, \"data\": dt, \"quem\": quem, \"pg\": pg, \"texto\": limpo, \"trecho\": trecho(tipo, limpo).strip()})\nordem = sorted(lista, key=lambda x: (x[\"data\"] or datetime.datetime(9999, 1, 1), x[\"i\"]))\n# ---------- 5. salvar ----------\nbase = os.path.splitext(os.path.basename(arqs[0]))[0]\nsaida = os.path.join(DOWN, base + \"-organizado\"); os.makedirs(saida, exist_ok=True)\nfd = lambda d: d.strftime(\"%d/%m/%Y\") if d else \"sem data\"\nwith open(os.path.join(saida, \"TEXTO-LIMPO.txt\"), \"w\", encoding=\"utf-8\") as f:\n for x in ordem: f.write(\"\\n\\n==== %s — %s — %s ====\\n%s\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"], x[\"texto\"]))\nwith open(os.path.join(saida, \"O-QUE-SAIU.txt\"), \"w\", encoding=\"utf-8\") as f:\n f.write(\"Linhas tiradas (rodapés, assinaturas, links, cabeçalhos repetidos):\\n\\n\" + \"\\n\".join(sorted(set(saiu))))\nmd = [\"# Processo \" + (CNJ or base) + \" — índice cronológico\", \"\",\n \"Gerado sem IA. Os trechos abaixo são COPIADOS do processo (não são resumo). Para a IA: resuma usando só este material e cite a página entre colchetes.\", \"\",\n \"| Data | Peça | Onde |\", \"|---|---|---|\"] + [\"| %s | %s | %s |\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"]) for x in ordem] + [\"\"]\nfor x in ordem:\n if x[\"trecho\"]: md += [\"## %s — %s [%s]\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"]), x[\"trecho\"], \"\"]\nopen(os.path.join(saida, \"PARA-IA.md\"), \"w\", encoding=\"utf-8\").write(\"\\n\".join(md))\ncards = []\nfor x in ordem:\n cards.append(' %s · %s %s%s %s %s ' % (\n fd(x[\"data\"]), H.escape(x[\"tipo\"]), H.escape(x[\"pg\"]), (\" · \" + H.escape(x[\"quem\"][:50])) if x[\"quem\"] else \"\",\n (' Trecho decisivo (copiado do processo): %s ' % H.escape(x[\"trecho\"]).replace(\"\\n\", \" \")) if x[\"trecho\"] else \"\",\n H.escape(x[\"texto\"])))\navis = (' ⚠️ %d página(s) sem texto (escaneadas/foto) — precisam de OCR: %s ' % (len(sem_texto), \", \".join(\"%s p.%d\" % (p[\"arq\"], p[\"n\"]) for p in sem_texto[:30]))) if sem_texto else \"\"\npag = (' %s '\n ' html,body{overscroll-behavior:none}body{font:15px/1.5 system-ui;max-width:820px;margin:0 auto;padding:12px 16px 40px;background:#f6f7f9;color:#1d2330}'\n '@media(prefers-color-scheme:dark){body{background:#0f141b;color:#e6edf3}.d{background:#18202b!important}.tr{background:#1f2a1f!important}}'\n '.d{background:#fff;border:1px solid #ccd;border-radius:10px;margin:8px 0;padding:8px 10px}summary{cursor:pointer}small{opacity:.7}'\n 'pre{white-space:pre-wrap;overflow-wrap:anywhere;font:13px/1.5 system-ui;max-height:60vh;overflow:auto}.tr{background:#eef8ee;border-radius:8px;padding:8px;margin:8px 0;white-space:normal}'\n '.av{color:#a16207}input{width:100%%;padding:9px;border-radius:8px;border:1px solid #ccd;font-size:15px} '\n ' 📂 %s %d peça(s) em ordem cronológica · %d página(s) %s'\n ' %s'\n ' q.oninput=function(){var v=q.value.toLowerCase();document.querySelectorAll(\".d\").forEach(function(d){var t=d.textContent.toLowerCase();d.style.display=!v||t.indexOf(v)>=0?\"\":\"none\";if(v&&t.indexOf(v)>=0)d.open=true})} ') % (\n H.escape(CNJ or base), H.escape(\"Processo \" + (CNJ or base)), len(ordem), len(paginas), avis, \"\".join(cards))\nopen(os.path.join(saida, \"PROCESSO-ORGANIZADO.html\"), \"w\", encoding=\"utf-8\").write(pag)\nprint(\"\\nPeças achadas (em ordem):\")\nfor x in ordem: print(\" %s %-24s %s\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"]))\nif sem_texto: print(\"Atenção: %d página(s) sem texto (foto/escaneada).\" % len(sem_texto))\nprint(\"\\nTirei %d linha(s) de rodapé/assinatura (lista em O-QUE-SAIU.txt). O texto do processo não foi cortado.\" % len(saiu))\nprint(\"Pasta:\", saida)\nprint(\" PROCESSO-ORGANIZADO.html -> abrir e ler (com busca)\")\nprint(\" PARA-IA.md -> levar para a IA resumir gastando pouco\")\nprint(\" TEXTO-LIMPO.txt -> o processo inteiro limpo, em ordem\")\nabrir_pasta(saida)\nprint(\"PRONTO\")\n", "desc": "Escolha o PDF do processo (ou vários PDFs/.docx/.txt): separa cada peça, descobre o tipo (petição, laudo, decisão, sentença…) e a data, põe em ORDEM CRONOLÓGICA, tira rodapés/assinaturas/links sem cortar o texto, e copia o trecho decisivo de cada peça. Gera página com busca + PARA-IA.md (para a IA resumir gastando pouco).", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ".pdf,.docx,.txt"}, {"id": "pr-verificar_pc", "nome": "🩺 Verificar o computador", "tipo": "py", "code": "# arquivo: verificar_pc.py\n# 🩺 Verificar o computador — Mostra se tem Python, Node, npm e Git, e o espaço livre. Não muda nada.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport platform\nprint(\"== Verificando o aparelho ==\")\nprint(\"Sistema:\", platform.system(), platform.release())\nprint(\"Pasta de downloads:\", DOWN)\nfor nome, cmd in [(\"Python\", \"python\"), (\"Node\", \"node\"), (\"npm\", \"npm\"), (\"Git\", \"git\")]:\n cam = shutil.which(cmd) or (shutil.which(\"py\") if cmd == \"python\" else None)\n if not cam:\n print(\" FALTA \", nome); continue\n try:\n v = subprocess.run([cam, \"--version\"], capture_output=True, text=True, timeout=20, shell=False).stdout.strip() or \"?\"\n except Exception as e:\n v = \"achei, mas não respondeu (\" + str(e)[:60] + \")\"\n print(\" OK \", nome.ljust(7), v.splitlines()[0] if v else \"\")\ntry:\n t, u, l = shutil.disk_usage(CASA)\n print(\"Espaço livre: %.1f GB de %.1f GB\" % (l / 1e9, t / 1e9))\nexcept Exception: pass\nprint(\"\\nO que FALTA dá para instalar de graça:\")\nprint(\" Node (para converter projetos da Replit): https://nodejs.org\")\nprint(\" Git: https://git-scm.com\")\nprint(\"PRONTO\")\n", "desc": "Mostra se tem Python, Node, npm e Git, e o espaço livre. Não muda nada.", "quando": "2026-12-10T22:50:00Z", "onde": "pc", "aceita": ""}, {"id": "pr-raio_x_projeto", "nome": "🔎 Raio-X do projeto (rotas, pontes, plano)", "tipo": "py", "code": "# arquivo: raio_x_projeto.py\n# 🔎 Raio-X do projeto (rotas, pontes, plano) — Escolha o .zip da Replit: mostra as telas, o que o app chama no servidor, o que está quebrado, as \"pontes\" para IA, modelos antigos e se o PLANO/manual da Replit confere com o código. Gera RAIO-X.md para levar à IA.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport re, zipfile, glob\nTEXTO = (\".ts\", \".tsx\", \".js\", \".jsx\", \".mjs\", \".cjs\", \".py\", \".md\", \".json\", \".html\", \".htm\", \".txt\", \".vue\")\nPULAR = re.compile(r\"(^|/)(node_modules|dist|build|\\.git|\\.cache|\\.next|coverage|attached_assets)(/|$)\")\ndef pegar_projeto(titulo):\n \"\"\"Escolhe o .zip (ou a pasta) do projeto. Devolve (nome, {caminho: texto}, pasta_ou_None).\"\"\"\n z = escolher(titulo + \" — escolha o .zip (Cancelar = escolher pasta)\", [(\"ZIP\", \"*.zip\")])\n pasta = None\n if not z:\n pasta = escolher(\"Ou escolha a PASTA do projeto\", pasta=True)\n if not z and not pasta:\n zs = sorted(glob.glob(os.path.join(DOWN, \"*.zip\")), key=os.path.getmtime)\n if not zs: print(\"Não achei .zip em\", DOWN); print(\"PRONTO\"); sys.exit()\n z = zs[-1]; print(\"Usei o .zip mais novo:\", z)\n arqs = {}\n if z:\n nome = os.path.splitext(os.path.basename(z))[0]\n with zipfile.ZipFile(z) as zz:\n ns = [n for n in zz.namelist() if not n.endswith(\"/\")]\n raiz = ns[0].split(\"/\")[0] + \"/\" if ns and all(\"/\" in n and n.split(\"/\")[0] == ns[0].split(\"/\")[0] for n in ns) else \"\"\n for n in ns:\n c = n[len(raiz):]\n if c and c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = zz.read(n).decode(\"utf-8\", \"replace\")\n except Exception: pass\n else:\n nome = os.path.basename(pasta.rstrip(\"/\\\\\"))\n for r, ds, fs in os.walk(pasta):\n for f in fs:\n c = os.path.relpath(os.path.join(r, f), pasta).replace(\"\\\\\", \"/\")\n if c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = open(os.path.join(r, f), encoding=\"utf-8\", errors=\"replace\").read()\n except Exception: pass\n print(\"Projeto:\", nome, \"-\", len(arqs), \"arquivo(s) de código/texto\")\n return nome, arqs, (z or pasta)\ndef linha_de(texto, pos): return texto.count(\"\\n\", 0, pos) + 1\n\nimport json, html as H\nnome, A, origem = pegar_projeto(\"Raio-X do projeto\")\nehServ = lambda c: bool(re.search(r\"(^|/)(server|api|backend|functions)/\", c)) or c.startswith((\"server.\", \"index.\")) and not c.endswith((\".tsx\", \".jsx\", \".md\"))\ncod = {c: t for c, t in A.items() if not c.endswith((\".md\", \".txt\", \".json\", \".html\", \".htm\"))}\n# 1) telas (rotas do app)\ntelas = []\nfor c, t in cod.items():\n if ehServ(c): continue\n for m in re.finditer(r\"\"\"\\bpath\\s*[:=]\\s*\\{?\\s*[\"'`](/[^\"'`\\s]*)[\"'`]\"\"\", t):\n if not m.group(1).startswith(\"/api\"): telas.append((m.group(1), c, linha_de(t, m.start())))\n# 2) chamadas do app ao servidor\nRE_CH = [r\"\"\"fetch\\(\\s*[`'\"](/[^`'\"?]*)\"\"\", r\"\"\"apiRequest\\(\\s*[\"'`](?:GET|POST|PUT|PATCH|DELETE)[\"'`]\\s*,\\s*[`'\"](/[^`'\"?]*)\"\"\",\n r\"\"\"apiRequest\\(\\s*[`'\"](/[^`'\"?]*)\"\"\", r\"\"\"axios\\.(?:get|post|put|patch|delete)\\(\\s*[`'\"](/[^`'\"?]*)\"\"\", r\"\"\"queryKey:\\s*\\[\\s*[`'\"](/api[^`'\"?]*)\"\"\"]\nchamadas = []\nfor c, t in cod.items():\n if ehServ(c): continue\n for r in RE_CH:\n for m in re.finditer(r, t): chamadas.append((m.group(1), c, linha_de(t, m.start())))\n# 3) rotas do servidor e \"pontes\" (o servidor chama outro site)\nservidor, pontes = [], []\nfor c, t in cod.items():\n defs = [(m.start(), m.group(1).upper(), m.group(2)) for m in re.finditer(r\"\"\"\\b(?:app|router|server|api|r)\\.(get|post|put|patch|delete|all)\\(\\s*[\"'`](/[^\"'`]*)\"\"\", t)]\n defs += [(m.start(), \"ROTA\", m.group(1)) for m in re.finditer(r\"\"\"@\\w+\\.route\\(\\s*[\"'](/[^\"']*)\"\"\", t)]\n for p, met, rota in defs: servidor.append((met, rota, c, linha_de(t, p)))\n for m in re.finditer(r\"\"\"https?://[A-Za-z0-9.\\-]+(?::\\d+)?(?:/[^\\s\"'`)<>]*)?\"\"\", t):\n url = m.group(0)\n if re.search(r\"(localhost|127\\.0\\.0\\.1|example\\.com|w3\\.org|schema\\.org|github\\.com/.+/(issues|blob))\", url): continue\n if not re.search(r\"(fetch|axios|request|https?\\.get|post|url|endpoint|base)\", t[max(0, m.start() - 160):m.start()], re.I): continue\n antes = [d for d in defs if d[0] %s \" % H.escape(l[3:]) if l.startswith(\"## \") else \" %s \" % H.escape(l[2:]) if l.startswith(\"# \") else \" %s \" % H.escape(l) for l in md if l)\nopen(os.path.join(saida, \"RAIO-X.html\"), \"w\", encoding=\"utf-8\").write(' Raio-X %s body{font:15px/1.5 system-ui;max-width:760px;margin:0 auto;padding:14px 16px;overflow-wrap:anywhere}h2{font-size:17px;margin-top:20px;border-bottom:1px solid #ccc} %s' % (H.escape(nome), corpo))\nprint(\"\\nResumo:\")\nprint(\" telas: %d | chamadas: %d | rotas no servidor: %d\" % (len(set(telas)), len(chamadas), len(servidor)))\nprint(\" ❌ chamadas sem rota: %d | 🌉 pontes: %d | ⚠️ modelos antigos: %d | ❌ imports quebrados: %d\" % (len(quebradas), len(pontes), sum(1 for m in modelos if m[1]), len(quebrados)))\nif planos: print(\" plano confere: %d de %d itens\" % (sum(1 for p in planos if p[3]), len(planos)))\nprint(\"Relatório em:\", saida, \"(RAIO-X.html para ler, RAIO-X.md para levar à IA)\")\nabrir_pasta(saida)\nprint(\"PRONTO\")\n", "desc": "Escolha o .zip da Replit: mostra as telas, o que o app chama no servidor, o que está quebrado, as \"pontes\" para IA, modelos antigos e se o PLANO/manual da Replit confere com o código. Gera RAIO-X.md para levar à IA.", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ".zip"}, {"id": "pr-pasta_replit", "nome": "🗂 Raio-X da pasta da Replit (o que presta e o que é lixo)", "tipo": "py", "code": "# arquivo: pasta_replit.py\n# 🗂 Raio-X da pasta da Replit (o que presta e o que é lixo) — Escolha a pasta ou o .zip gigante que você baixou da Replit: mostra quanto é lixo (node_modules, .pythonlibs, .cache…), acha APKs e scripts Python que fazem APK, as skills e a memória da IA (replit.md), e junta numa linha do tempo TODOS os textos que você colou para a Replit. Guarda só o essencial num .zip pequeno. Não apaga nada.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport zipfile, re, datetime, html as H\nLIXO = re.compile(r\"(^|/)(node_modules|\\.pythonlibs|\\.cache|\\.upm|__pycache__|\\.npm|\\.venv|venv|site-packages|\\.git|dist|build|\\.next|\\.gradle|\\.expo|coverage)(/|$)\")\nz = escolher(\"Escolha o .zip baixado da Replit (Cancelar = escolher a pasta)\", [(\"ZIP\", \"*.zip\")])\npasta = None if z else escolher(\"Escolha a PASTA baixada da Replit\", pasta=True)\nif not z and not pasta:\n import glob\n zs = sorted(glob.glob(os.path.join(DOWN, \"*.zip\")), key=os.path.getmtime)\n if not zs: print(\"Não achei .zip em\", DOWN); print(\"PRONTO\"); sys.exit()\n z = zs[-1]; print(\"Usei o .zip mais novo:\", z)\nitens = [] # (caminho, tamanho)\nif z:\n zz = zipfile.ZipFile(z); nome = os.path.splitext(os.path.basename(z))[0]\n for i in zz.infolist():\n if not i.is_dir(): itens.append((i.filename, i.file_size))\n ler = lambda c: zz.read(c)\nelse:\n nome = os.path.basename(pasta.rstrip(\"/\\\\\"))\n for r, ds, fs in os.walk(pasta):\n rel = os.path.relpath(r, pasta).replace(\"\\\\\", \"/\")\n if LIXO.search(rel + \"/\"): # não entra nas pastas de lixo, só soma o tamanho\n tot = 0\n for r2, _, f2 in os.walk(r):\n for f in f2:\n try: tot += os.path.getsize(os.path.join(r2, f))\n except OSError: pass\n itens.append((rel + \"/(pasta inteira)\", tot)); ds[:] = []; continue\n for f in fs:\n c = os.path.join(r, f)\n try: itens.append((os.path.relpath(c, pasta).replace(\"\\\\\", \"/\"), os.path.getsize(c)))\n except OSError: pass\n ler = lambda c: open(os.path.join(pasta, c), \"rb\").read()\nprint(\"Arquivos:\", len(itens), \"| tamanho total: %.1f MB\" % (sum(t for _, t in itens) / 1e6))\nCAT = [\n (\"🗑 Lixo (pode apagar — o app baixa de novo)\", lambda c: LIXO.search(c)),\n (\"📦 APK / EXE achados\", lambda c: c.lower().endswith((\".apk\", \".aab\", \".exe\", \".msi\"))),\n (\"💬 Seus pedidos para a Replit (textos colados)\", lambda c: \"attached_assets/\" in c and c.lower().endswith((\".txt\", \".md\"))),\n (\"🖼 Imagens e arquivos que você mandou\", lambda c: \"attached_assets/\" in c),\n (\"🧠 Skills (instruções da IA)\", lambda c: \"/skills/\" in \"/\" + c.lower() or \"skill\" in c.lower().split(\"/\")[-1]),\n (\"🤖 Estado do agente da Replit\", lambda c: c.startswith((\".local/\", \".agents/\", \".replit-agent\")) or \"/.local/state/\" in c),\n (\"📘 Manuais / memória da IA (.md)\", lambda c: c.lower().endswith(\".md\") or c.split(\"/\")[-1].lower() in (\"replit.md\", \"claude.md\", \"gemini.md\", \"agents.md\")),\n (\"🐍 Scripts Python\", lambda c: c.lower().endswith(\".py\")),\n (\"🗣 Voz / TTS\", lambda c: re.search(r\"tts|voz|voice|speech\", c, re.I)),\n (\"⚙️ Configuração do projeto\", lambda c: c.split(\"/\")[-1] in (\".replit\", \"replit.nix\", \"package.json\", \"pyproject.toml\", \"requirements.txt\", \"vite.config.ts\", \"tsconfig.json\", \"capacitor.config.json\", \"buildozer.spec\")),\n (\"💻 Código do app\", lambda c: re.search(r\"\\.(tsx?|jsx?|mjs|cjs|html?|css|json|kt|java|xml|gradle)$\", c, re.I)),\n (\"❔ Outros\", lambda c: True)]\ngrupos = {n: [] for n, _ in CAT}\nfor c, t in itens:\n for n, f in CAT:\n if f(c): grupos[n].append((c, t)); break\n# scripts que fazem APK\nfazApk = []\nfor c, t in grupos[\"🐍 Scripts Python\"]:\n try:\n s = ler(c).decode(\"utf-8\", \"replace\")\n if re.search(r\"apksigner|zipalign|aapt|keystore|buildozer|AndroidManifest|\\.apk\\b|jarsigner|p4a|python-for-android\", s, re.I): fazApk.append(c)\n except Exception: pass\n# linha do tempo dos pedidos (o nome tem a hora: Pasted-...-1733750000000_...)\npedidos = []\nfor c, t in grupos[\"💬 Seus pedidos para a Replit (textos colados)\"]:\n m = re.search(r\"(1[6-9]\\d{11})\", c)\n quando = datetime.datetime.fromtimestamp(int(m.group(1)) / 1000) if m else None\n try: txt = ler(c).decode(\"utf-8\", \"replace\")\n except Exception: txt = \"\"\n pedidos.append((quando, c, txt))\npedidos.sort(key=lambda x: (x[0] or datetime.datetime(1970, 1, 1), x[1]))\n# ---------- salvar ----------\nsaida = os.path.join(DOWN, nome + \"-raio-x-replit\"); os.makedirs(saida, exist_ok=True)\nmb = lambda l: sum(t for _, t in l) / 1e6\nwith open(os.path.join(saida, \"PEDIDOS-REPLIT.md\"), \"w\", encoding=\"utf-8\") as f:\n f.write(\"# O que você pediu para a Replit (em ordem)\\n\\n\")\n for q, c, txt in pedidos: f.write(\"## %s — %s\\n\\n%s\\n\\n\" % (q.strftime(\"%d/%m/%Y %H:%M\") if q else \"sem data\", c.split(\"/\")[-1], txt.strip()[:20000]))\nLEVAR = [\"📦 APK / EXE achados\", \"💬 Seus pedidos para a Replit (textos colados)\", \"🧠 Skills (instruções da IA)\", \"🤖 Estado do agente da Replit\",\n \"📘 Manuais / memória da IA (.md)\", \"🐍 Scripts Python\", \"🗣 Voz / TTS\", \"⚙️ Configuração do projeto\", \"💻 Código do app\", \"🖼 Imagens e arquivos que você mandou\"]\ness = os.path.join(saida, nome + \"-essencial.zip\"); n = 0; pulados = 0\nwith zipfile.ZipFile(ess, \"w\", zipfile.ZIP_DEFLATED) as out:\n for g in LEVAR:\n for c, t in grupos[g]:\n if c.endswith(\"(pasta inteira)\"): continue\n if t > 25e6 and not c.lower().endswith((\".apk\", \".exe\")): pulados += 1; continue\n try: out.writestr(c, ler(c)); n += 1\n except Exception: pulados += 1\nlinhas = []\nfor g, _ in CAT:\n l = grupos[g]\n if not l: continue\n linhas.append(\" %s %d arquivo(s) · %.1f MB \" % (H.escape(g), len(l), mb(l)))\n mostrar = sorted(l, key=lambda x: -x[1])[:60] if g.startswith(\"🗑\") else l[:200]\n linhas.append(\" \" + \"\".join(\" %s %.0f KB %s \" % (H.escape(c), t / 1024, \" 🔧 faz APK \" if c in fazApk else \"\") for c, t in mostrar) + (\" … \" if len(l) > len(mostrar) else \"\") + \" \")\npag = (' Raio-X da pasta '\n ' html,body{overscroll-behavior:none}body{font:15px/1.5 system-ui;max-width:860px;margin:0 auto;padding:12px 16px 40px;overflow-wrap:anywhere}h2{font-size:16px;margin-top:20px}small{opacity:.65;font-weight:normal}li{font-size:13px} '\n ' 🗂 Raio-X da pasta: %s %.1f MB no total · %.1f MB é lixo (pacotes que o app baixa de novo). '\n ' 📦 %s tem só o que importa (%d arquivos). 💬 PEDIDOS-REPLIT.md tem os %d textos que você colou para a Replit, em ordem de data. %s') % (\n H.escape(nome), sum(t for _, t in itens) / 1e6, mb(grupos[CAT[0][0]]), H.escape(os.path.basename(ess)), n, len(pedidos), \"\".join(linhas))\nopen(os.path.join(saida, \"RAIO-X-PASTA.html\"), \"w\", encoding=\"utf-8\").write(pag)\nprint(\"\\nO que tem na pasta:\")\nfor g, _ in CAT:\n if grupos[g]: print(\" %-48s %5d arq. %8.1f MB\" % (g, len(grupos[g]), mb(grupos[g])))\nif fazApk: print(\"\\n🔧 Scripts que fazem APK:\", *fazApk, sep=\"\\n \")\nif grupos[\"📦 APK / EXE achados\"]: print(\"\\n📦 APK/EXE dentro da pasta:\", *(\"%s (%.0f KB)\" % (c, t / 1024) for c, t in grupos[\"📦 APK / EXE achados\"]), sep=\"\\n \")\nprint(\"\\nGuardei só o essencial em:\", ess, \"(%d arquivos%s)\" % (n, \", %d grandes demais ficaram de fora\" % pulados if pulados else \"\"))\nprint(\"Nada foi apagado. A pasta original está intacta.\")\nabrir_pasta(saida)\nprint(\"PRONTO\")\n", "desc": "Escolha a pasta ou o .zip gigante que você baixou da Replit: mostra quanto é lixo (node_modules, .pythonlibs, .cache…), acha APKs e scripts Python que fazem APK, as skills e a memória da IA (replit.md), e junta numa linha do tempo TODOS os textos que você colou para a Replit. Guarda só o essencial num .zip pequeno. Não apaga nada.", "quando": "2026-12-10T22:40:00Z", "onde": "ambos", "aceita": ".zip"}, {"id": "pr-trocar_gemini", "nome": "🔁 Trocar o Gemini antigo", "tipo": "py", "code": "# arquivo: trocar_gemini.py\n# 🔁 Trocar o Gemini antigo — Faz uma CÓPIA do projeto trocando modelos velhos (gemini-pro, 1.5, 2.0…) pelo novo. Avisa se usa o SDK antigo. O original fica intacto.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport re, zipfile, glob\nTEXTO = (\".ts\", \".tsx\", \".js\", \".jsx\", \".mjs\", \".cjs\", \".py\", \".md\", \".json\", \".html\", \".htm\", \".txt\", \".vue\")\nPULAR = re.compile(r\"(^|/)(node_modules|dist|build|\\.git|\\.cache|\\.next|coverage|attached_assets)(/|$)\")\ndef pegar_projeto(titulo):\n \"\"\"Escolhe o .zip (ou a pasta) do projeto. Devolve (nome, {caminho: texto}, pasta_ou_None).\"\"\"\n z = escolher(titulo + \" — escolha o .zip (Cancelar = escolher pasta)\", [(\"ZIP\", \"*.zip\")])\n pasta = None\n if not z:\n pasta = escolher(\"Ou escolha a PASTA do projeto\", pasta=True)\n if not z and not pasta:\n zs = sorted(glob.glob(os.path.join(DOWN, \"*.zip\")), key=os.path.getmtime)\n if not zs: print(\"Não achei .zip em\", DOWN); print(\"PRONTO\"); sys.exit()\n z = zs[-1]; print(\"Usei o .zip mais novo:\", z)\n arqs = {}\n if z:\n nome = os.path.splitext(os.path.basename(z))[0]\n with zipfile.ZipFile(z) as zz:\n ns = [n for n in zz.namelist() if not n.endswith(\"/\")]\n raiz = ns[0].split(\"/\")[0] + \"/\" if ns and all(\"/\" in n and n.split(\"/\")[0] == ns[0].split(\"/\")[0] for n in ns) else \"\"\n for n in ns:\n c = n[len(raiz):]\n if c and c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = zz.read(n).decode(\"utf-8\", \"replace\")\n except Exception: pass\n else:\n nome = os.path.basename(pasta.rstrip(\"/\\\\\"))\n for r, ds, fs in os.walk(pasta):\n for f in fs:\n c = os.path.relpath(os.path.join(r, f), pasta).replace(\"\\\\\", \"/\")\n if c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = open(os.path.join(r, f), encoding=\"utf-8\", errors=\"replace\").read()\n except Exception: pass\n print(\"Projeto:\", nome, \"-\", len(arqs), \"arquivo(s) de código/texto\")\n return nome, arqs, (z or pasta)\ndef linha_de(texto, pos): return texto.count(\"\\n\", 0, pos) + 1\n\nNOVO = \"gemini-3.8-flash\" # >\", cmd); return subprocess.run(cmd, cwd=raiz, shell=True).returncode\nif roda(\"npm install --no-audit --no-fund\") != 0: print(\"\\nO npm install deu erro (veja acima).\"); print(\"PRONTO\"); sys.exit()\n# o build da Replit às vezes dá erro só na parte do servidor; a pasta das telas sai mesmo assim\nif \"build\" in scripts: roda(\"npm run build\")\nelse: roda(\"npx --yes vite build\")\ncands = [d for d in [os.path.join(raiz, \"dist\", \"public\"), os.path.join(raiz, \"dist\"), os.path.join(raiz, \"client\", \"dist\"), os.path.join(raiz, \"build\")] if os.path.exists(os.path.join(d, \"index.html\"))]\nif not cands: print(\"\\nNão saiu a pasta com index.html. O erro está acima.\"); print(\"PRONTO\"); sys.exit()\ndestino = os.path.join(DOWN, nome + \"-html\")\nif os.path.exists(destino): shutil.rmtree(destino)\nshutil.copytree(cands[0], destino)\nprint(\"\\nPronto! Versão HTML em:\", destino)\nprint(\"Lembrete: o que vinha do servidor da Replit (banco, login, /api) não vem junto.\")\nabrir_pasta(destino)\nprint(\"PRONTO\")\n", "desc": "Escolha o .zip da Replit: ele instala, monta e entrega a pasta em HTML. Precisa do Node.", "quando": "2026-12-10T22:50:00Z", "onde": "pc", "aceita": ""}, {"id": "pr-organizar_downloads", "nome": "🗂 Organizar a pasta Downloads", "tipo": "py", "code": "# arquivo: organizar_downloads.py\n# 🗂 Organizar a pasta Downloads — Separa os arquivos em pastas (PDFs, Imagens, Documentos…). Não apaga nada e dá para desfazer.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport json\nGRUPOS = {\n \"PDFs\": \".pdf\", \"Imagens\": \".jpg .jpeg .png .gif .webp .heic .bmp .svg\",\n \"Documentos\": \".doc .docx .odt .rtf .txt .md\", \"Planilhas\": \".xls .xlsx .ods .csv\",\n \"Compactados\": \".zip .rar .7z .tar .gz\", \"Programas\": \".exe .msi .apk .bat\",\n \"Audio e Video\": \".mp3 .ogg .opus .m4a .wav .mp4 .mkv .webm .mov\",\n \"Paginas e Codigo\": \".html .htm .js .css .json .py .ts .tsx\",\n}\nPULA = (\".crdownload\", \".part\", \".tmp\", \".download\")\npasta = escolher(\"Qual pasta organizar? (Cancelar = Downloads)\", pasta=True) or DOWN\nprint(\"Organizando:\", pasta)\nlog, n = [], 0\nfor nome in sorted(os.listdir(pasta)):\n cam = os.path.join(pasta, nome)\n if not os.path.isfile(cam) or nome.startswith(\"_organizador\") or nome.lower().endswith(PULA): continue\n ext = os.path.splitext(nome)[1].lower()\n grupo = next((g for g, e in GRUPOS.items() if ext and ext in e.split()), \"Outros\")\n dest_dir = os.path.join(pasta, grupo); os.makedirs(dest_dir, exist_ok=True)\n dest = os.path.join(dest_dir, nome); i = 2\n while os.path.exists(dest):\n b, e = os.path.splitext(nome); dest = os.path.join(dest_dir, \"%s (%d)%s\" % (b, i, e)); i += 1\n shutil.move(cam, dest); log.append([cam, dest]); n += 1\n print(\" ->\", grupo + \"/\", os.path.basename(dest))\nwith open(os.path.join(pasta, \"_organizador_log.json\"), \"w\", encoding=\"utf-8\") as f:\n json.dump(log, f, ensure_ascii=False, indent=1)\nprint(\"\\n%d arquivo(s) guardados em pastas. Nada foi apagado.\" % n)\nprint(\"Para voltar como estava: receita 'Desfazer organização'.\")\nabrir_pasta(pasta)\nprint(\"PRONTO\")\n", "desc": "Separa os arquivos em pastas (PDFs, Imagens, Documentos…). Não apaga nada e dá para desfazer.", "quando": "2026-12-10T22:50:00Z", "onde": "pc", "aceita": ""}, {"id": "pr-desfazer_organizar", "nome": "↩️ Desfazer organização", "tipo": "py", "code": "# arquivo: desfazer_organizar.py\n# ↩️ Desfazer organização — Volta os arquivos para onde estavam antes do \"Organizar\".\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport json\npasta = escolher(\"Qual pasta voltar como era? (Cancelar = Downloads)\", pasta=True) or DOWN\narq = os.path.join(pasta, \"_organizador_log.json\")\nif not os.path.exists(arq):\n print(\"Não achei o registro da organização nesta pasta:\", pasta); print(\"PRONTO\"); sys.exit()\nlog = json.load(open(arq, encoding=\"utf-8\")); n = 0\nfor orig, dest in reversed(log):\n if os.path.exists(dest) and not os.path.exists(orig):\n shutil.move(dest, orig); n += 1\nfor g in set(os.path.dirname(d) for _, d in log):\n try: os.rmdir(g)\n except OSError: pass\nos.rename(arq, arq + \".usado\")\nprint(\"%d arquivo(s) voltaram para o lugar.\" % n)\nprint(\"PRONTO\")\n", "desc": "Volta os arquivos para onde estavam antes do \"Organizar\".", "quando": "2026-12-10T22:50:00Z", "onde": "pc", "aceita": ""}, {"id": "pr-achar_repetidos", "nome": "👯 Achar arquivos repetidos", "tipo": "py", "code": "# arquivo: achar_repetidos.py\n# 👯 Achar arquivos repetidos — Lista os arquivos iguais e quanto espaço dá para liberar. Não apaga nada.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport hashlib\npasta = escolher(\"Em qual pasta procurar repetidos? (Cancelar = Downloads)\", pasta=True) or DOWN\nprint(\"Procurando repetidos em:\", pasta, \"(não apago nada)\")\npor_tam = {}\nfor raiz, dirs, arqs in os.walk(pasta):\n dirs[:] = [d for d in dirs if not d.startswith(\".\")]\n for a in arqs:\n c = os.path.join(raiz, a)\n try: por_tam.setdefault(os.path.getsize(c), []).append(c)\n except OSError: pass\ngrupos = []\nfor tam, lista in por_tam.items():\n if len(lista) 1]\ngrupos.sort(key=lambda x: -x[0] * (len(x[1]) - 1))\ntotal = sum(t * (len(g) - 1) for t, g in grupos)\nlinhas = [\"REPETIDOS em %s — dá para liberar %.1f MB\" % (pasta, total / 1e6), \"\"]\nfor t, g in grupos:\n linhas.append(\"%.2f MB x%d:\" % (t / 1e6, len(g)))\n linhas += [\" \" + c for c in g]; linhas.append(\"\")\nrel = os.path.join(pasta, \"_repetidos.txt\")\nopen(rel, \"w\", encoding=\"utf-8\").write(\"\\n\".join(linhas))\nprint(\"\\n\".join(linhas[:40]))\nprint(\"%d grupo(s) de repetidos. Lista completa em: %s\" % (len(grupos), rel))\nprint(\"PRONTO\")\n", "desc": "Lista os arquivos iguais e quanto espaço dá para liberar. Não apaga nada.", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ""}, {"id": "pr-juntar_pdfs", "nome": "📎 Juntar PDFs", "tipo": "py", "code": "# arquivo: juntar_pdfs.py\n# 📎 Juntar PDFs — Escolha vários PDFs e eles viram um só (na ordem do nome).\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport datetime\npypdf = garantir(\"pypdf\")\narqs = escolher(\"Escolha os PDFs para juntar (na ordem do nome)\", [(\"PDF\", \"*.pdf\")], varios=True)\nif not arqs:\n pj = os.path.join(DOWN, \"Juntar\")\n os.makedirs(pj, exist_ok=True)\n arqs = [os.path.join(pj, a) for a in os.listdir(pj) if a.lower().endswith(\".pdf\")]\n if not arqs:\n print(\"Ponha os PDFs na pasta\", pj, \"e rode de novo.\"); print(\"PRONTO\"); sys.exit()\narqs = sorted(arqs, key=lambda c: os.path.basename(c).lower())\nw = pypdf.PdfWriter(); pags = 0\nfor c in arqs:\n try:\n r = pypdf.PdfReader(c)\n for p in r.pages: w.add_page(p); pags += 1\n print(\" +\", os.path.basename(c), \"(%d pág.)\" % len(r.pages))\n except Exception as e:\n print(\" ! pulei\", os.path.basename(c), \"-\", str(e)[:80])\nsaida = os.path.join(os.path.dirname(arqs[0]), \"juntado_\" + datetime.datetime.now().strftime(\"%Y%m%d_%H%M\") + \".pdf\")\nwith open(saida, \"wb\") as f: w.write(f)\nprint(\"\\nJuntei %d arquivo(s), %d página(s): %s\" % (len(arqs), pags, saida))\nabrir_pasta(os.path.dirname(saida))\nprint(\"PRONTO\")\n", "desc": "Escolha vários PDFs e eles viram um só (na ordem do nome).", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ".pdf"}, {"id": "pr-pdf_para_texto", "nome": "📄 PDF para texto", "tipo": "py", "code": "# arquivo: pdf_para_texto.py\n# 📄 PDF para texto — Tira o texto do PDF e salva um .txt do lado, com o número de cada página.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\npypdf = garantir(\"pypdf\")\narq = escolher(\"Escolha o PDF\", [(\"PDF\", \"*.pdf\")])\nif not arq:\n pdfs = sorted([os.path.join(DOWN, a) for a in os.listdir(DOWN) if a.lower().endswith(\".pdf\")], key=os.path.getmtime)\n if not pdfs: print(\"Não achei PDF em\", DOWN); print(\"PRONTO\"); sys.exit()\n arq = pdfs[-1]; print(\"Usei o PDF mais novo:\", arq)\nr = pypdf.PdfReader(arq); partes, vazias = [], 0\nfor i, p in enumerate(r.pages, 1):\n t = (p.extract_text() or \"\").strip()\n if not t: vazias += 1\n partes.append(\"[p. %d]\\n%s\" % (i, t))\nsaida = os.path.splitext(arq)[0] + \".txt\"\nopen(saida, \"w\", encoding=\"utf-8\").write(\"\\n\\n\".join(partes))\nprint(\"%d página(s) -> %s\" % (len(r.pages), saida))\nif vazias: print(\"Atenção: %d página(s) sem texto (são foto/escaneadas — precisam de OCR).\" % vazias)\nprint(\"PRONTO\")\n", "desc": "Tira o texto do PDF e salva um .txt do lado, com o número de cada página.", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ".pdf"}]; /* 15/12: 🧰 Arrumar ferramentas (versão pronta) */ (function(){var r={"id": "pr-arrumar_ferramentas", "nome": "🧰 Arrumar ferramentas (versão pronta)", "tipo": "py", "onde": "ambos", "aceita": ".zip", "desc": "Projeto com muitas ferramentas HTML (ou o que o 🧩 Montar criou): tira as igualzinhas, fica só a versão mais nova de cada (TSX A/B/C → a C), dá o nome de dentro ao \"download (3)\" e cria a pasta versao-pronta/ limpa: index com cartões + ferramentas/. Nada é apagado do projeto.", "code": "# arquivo: arrumar_ferramentas.py\n# 🧰 Arrumar ferramentas (versão pronta) — Escolha o .zip do projeto com muitas ferramentas HTML (ou o que o 🧩 Montar criou): tira as igualzinhas, fica só a versão mais nova de cada (TSX A/B/C → a C), dá o nome de dentro ao \"download (3)\" e cria a pasta versao-pronta/ limpa (index com cartões + ferramentas/). Nada é apagado.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport re, zipfile, glob\nTEXTO = (\".ts\", \".tsx\", \".js\", \".jsx\", \".mjs\", \".cjs\", \".py\", \".md\", \".json\", \".html\", \".htm\", \".txt\", \".vue\")\nPULAR = re.compile(r\"(^|/)(node_modules|dist|build|\\.git|\\.cache|\\.next|coverage|attached_assets)(/|$)\")\ndef pegar_projeto(titulo):\n \"\"\"Escolhe o .zip (ou a pasta) do projeto. Devolve (nome, {caminho: texto}, pasta_ou_None).\"\"\"\n z = escolher(titulo + \" — escolha o .zip (Cancelar = escolher pasta)\", [(\"ZIP\", \"*.zip\")])\n pasta = None\n if not z:\n pasta = escolher(\"Ou escolha a PASTA do projeto\", pasta=True)\n if not z and not pasta:\n zs = sorted(glob.glob(os.path.join(DOWN, \"*.zip\")), key=os.path.getmtime)\n if not zs: print(\"Não achei .zip em\", DOWN); print(\"PRONTO\"); sys.exit()\n z = zs[-1]; print(\"Usei o .zip mais novo:\", z)\n arqs = {}\n if z:\n nome = os.path.splitext(os.path.basename(z))[0]\n with zipfile.ZipFile(z) as zz:\n ns = [n for n in zz.namelist() if not n.endswith(\"/\")]\n raiz = ns[0].split(\"/\")[0] + \"/\" if ns and all(\"/\" in n and n.split(\"/\")[0] == ns[0].split(\"/\")[0] for n in ns) else \"\"\n for n in ns:\n c = n[len(raiz):]\n if c and c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = zz.read(n).decode(\"utf-8\", \"replace\")\n except Exception: pass\n else:\n nome = os.path.basename(pasta.rstrip(\"/\\\\\"))\n for r, ds, fs in os.walk(pasta):\n for f in fs:\n c = os.path.relpath(os.path.join(r, f), pasta).replace(\"\\\\\", \"/\")\n if c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = open(os.path.join(r, f), encoding=\"utf-8\", errors=\"replace\").read()\n except Exception: pass\n print(\"Projeto:\", nome, \"-\", len(arqs), \"arquivo(s) de código/texto\")\n return nome, arqs, (z or pasta)\ndef linha_de(texto, pos): return texto.count(\"\\n\", 0, pos) + 1\n\nimport json, hashlib, html as H\nnome, A, origem = pegar_projeto(\"Arrumar ferramentas (versão pronta)\")\nMOLDE = ' \\n \\n __TITULO__"
- Usa: 🤖 IA, 📝 Word, 🗜 ZIP, 🧮 Cálculo judicial, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: generativelanguage.googleapis.com, api.groq.com, openrouter.ai, api.openai.com, nodejs.org, git-scm.com, api.anthropic.com, cdnjs.cloudflare.com
- Algumas funções: esc, pintar, semChiclete, abrir, fechar
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/mini-juridico/js/lib/receitas-prontas.js** — 130.4 KB, 12 linhas, 5 funções
- O que faz: "%s '\n ' html,body{overscroll-behavior:none}body{font:15px/1.5 system-ui;max-width:820px;margin:0 auto;padding:12px 16px 40px;background:#f6f7f9;color:#1d2330}'\n '@media(prefers-color-scheme:dark){body{background:#0f141b;color:#e6edf3}.d{background:#18202b!important}.tr{background:#1f2a1f!important}}'\n '.d{background:#fff;border:1px solid #ccd;border-radius:10px;margin:8px 0;padding:8px 10px}summary{cursor:pointer}small{opacity:.7}'\n 'pre{white-space:pre-wrap;overflow-wrap:anywhere;font:13px/1.5 system-ui;max-height:60vh;overflow:auto}.tr{background:#eef8ee;border-radius:8px;padding:8px;margin:8px 0;white-space:normal}'\n '.av{color:#a16207}input{width:100%%;padding:9px;border-radius:8px;border:1px solid #ccd;font-size:15px} '\n ' 📂 %s %d peça(s) em ordem cronológica · %d página(s) %s'\n ' %s'\n ' q.oninput=function(){var v=q.value.toLowerCase();document.querySelectorAll(\".d\").forEach(function(d){var t=d.textContent.toLowerCase();d.style.display=!v||t.indexOf(v)>=0?\"\":\"none\";if(v&&t.indexOf(v)>=0)d.open=true})} ') % (\n H.escape(CNJ or base), H.escape(\"Processo \" + (CNJ or base)), len(ordem), len(paginas), avis, \"\".join(cards))\nopen(os.path.join(saida, \"PROCESSO-ORGANIZADO.html\"), \"w\", encoding=\"utf-8\").write(pag)\nprint(\"\\nPeças achadas (em ordem):\")\nfor x in ordem: print(\" %s %-24s %s\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"]))\nif sem_texto: print(\"Atenção: %d página(s) sem texto (foto/escaneada).\" % len(sem_texto))\nprint(\"\\nTirei %d linha(s) de rodapé/assinatura (lista em O-QUE-SAIU.txt). O texto do processo não foi cortado.\" % len(saiu))\nprint(\"Pasta:\", saida)\nprint(\" PROCESSO-ORGANIZADO.html -> abrir e ler (com busca)\")\nprint(\" PARA-IA.md -> levar para a IA resumir gastando pouco\")\nprint(\" TEXTO-LIMPO.txt -> o processo inteiro limpo, em ordem\")\n\n# ---------- 6. resumo com IA (grátis) ----------\nimport urllib.request, urllib.error\nARQ_CHAVE = os.path.join(os.path.expanduser(\"~\"), \".sk_chave_ia\")\ndef pedir_chave():\n k = os.environ.get(\"SK_CHAVE_IA\", \"\").strip()\n if not k and os.path.exists(ARQ_CHAVE):\n k = open(ARQ_CHAVE, encoding=\"utf-8\").read().strip()\n if k: return k\n print(\"\\nPara o RESUMO, preciso de uma chave de IA GRÁTIS (fica só neste computador, em\", ARQ_CHAVE + \").\")\n print(\" Gemini: aistudio.google.com · Groq: console.groq.com · OpenRouter: openrouter.ai · ou escreva ollama\")\n try:\n import tkinter as tk\n from tkinter import simpledialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n k = simpledialog.askstring(\"Chave da IA\", \"Cole a chave (Gemini, Groq, OpenRouter) ou escreva ollama.\\nFica só neste computador.\", show=\"*\") or \"\"\n r.destroy()\n except Exception:\n try: k = input(\"Cole a chave aqui e aperte Enter (ou só Enter para pular): \").strip()\n except Exception: k = \"\"\n if k:\n with open(ARQ_CHAVE, \"w\", encoding=\"utf-8\") as f: f.write(k)\n try: os.chmod(ARQ_CHAVE, 0o600)\n except Exception: pass\n return k\ndef http(url, dados=None, cab=None):\n req = urllib.request.Request(url, data=json.dumps(dados).encode() if dados is not None else None, headers=dict({\"Content-Type\": \"application/json\"}, **(cab or {})))\n with urllib.request.urlopen(req, timeout=180) as r: return json.loads(r.read().decode(\"utf-8\"))\ndef escolher_modelo(lista, prefs):\n for p in prefs:\n for m in lista:\n if p in m: return m\n return lista[0] if lista else None\ndef perguntar_ia(chave, sistema, texto):\n base = os.environ.get(\"SK_IA_BASE\")\n if chave.startswith(\"AIza\") and not base:\n ms = http(\"https://generativelanguage.googleapis.com/v1beta/models?key=\" + chave).get(\"models\", [])\n nomes = [m[\"name\"].replace(\"models/\", \"\") for m in ms if \"generateContent\" in m.get(\"supportedGenerationMethods\", [])]\n mod = os.environ.get(\"SK_MODELO\") or escolher_modelo([n for n in nomes if \"flash\" in n and \"lite\" not in n] or nomes, [\"flash\"])\n print(\"🤖 Gemini, modelo\", mod)\n j = http(\"https://generativelanguage.googleapis.com/v1beta/models/\" + mod + \":generateContent?key=\" + chave,\n {\"systemInstruction\": {\"parts\": [{\"text\": sistema}]}, \"contents\": [{\"role\": \"user\", \"parts\": [{\"text\": texto}]}]})\n return \"\".join(p.get(\"text\", \"\") for p in j[\"candidates\"][0][\"content\"][\"parts\"])\n if not base:\n base = \"https://api.groq.com/openai/v1\" if chave.startswith(\"gsk_\") else \"https://openrouter.ai/api/v1\" if chave.startswith(\"sk-or-\") else \"http://localhost:11434/v1\" if chave.lower() == \"ollama\" else \"https://api.openai.com/v1\"\n cab = {} if chave.lower() == \"ollama\" else {\"Authorization\": \"Bearer \" + chave}\n mod = os.environ.get(\"SK_MODELO\")\n if not mod:\n try: nomes = [m[\"id\"] for m in http(base + \"/models\", cab=cab).get(\"data\", [])]\n except Exception: nomes = []\n mod = escolher_modelo(nomes, [\":free\", \"70b\", \"versatile\", \"llama\", \"qwen\", \"gpt\"]) if \"openrouter\" in base else escolher_modelo(nomes, [\"70b\", \"versatile\", \"llama\", \"qwen\", \"gpt\"])\n print(\"🤖\", base.split(\"/\")[2], \"modelo\", mod)\n j = http(base + \"/chat/completions\", {\"model\": mod, \"messages\": [{\"role\": \"system\", \"content\": sistema}, {\"role\": \"user\", \"content\": texto}]}, cab)\n return j[\"choices\"][0][\"message\"][\"content\"]\nSISTEMA = (\"Você é assistente de um advogado brasileiro. Responda em português simples. Use SÓ o material do processo enviado — \"\n \"não invente fatos, datas, números de processo nem jurisprudência. Cite a página entre colchetes, ex.: [p.12]. \"\n \"Se algo não estiver no material, diga 'não consta no material'.\")\nPEDIDO = (\"Faça um RESUMO deste processo com estas partes:\\n\"\n \"1) EM QUE PÉ ESTÁ (situação atual, em 2 ou 3 frases)\\n2) LINHA DO TEMPO (data — o que aconteceu [página])\\n\"\n \"3) ÚLTIMA DECISÃO e o que ela manda fazer\\n4) PRAZOS E PRÓXIMO PASSO POSSÍVEL (deixe claro que o advogado deve conferir o prazo no sistema)\\n\"\n \"5) PONTOS DE ATENÇÃO (o que pode dar problema)\\n\\nMATERIAL:\\n\\n\")\nmaterial = open(os.path.join(saida, \"PARA-IA.md\"), encoding=\"utf-8\").read()\nlimpo = open(os.path.join(saida, \"TEXTO-LIMPO.txt\"), encoding=\"utf-8\").read()\nif len(material) + len(limpo) Resumo body{font:16px/1.6 system-ui;max-width:780px;margin:0 auto;padding:14px 16px;white-space:pre-wrap} ' + H.escape(\"Resumo do processo \" + (CNJ or base) + \"\\n(Feito por IA a partir do PDF — confira as páginas e os prazos no sistema.)\\n\\n\" + resumo))\n print(\"\\n\" + \"=\" * 60 + \"\\n\" + resumo + \"\\n\" + \"=\" * 60)\n print(\"\\n✅ Resumo salvo em RESUMO-IA.md e RESUMO-IA.html\")\n except urllib.error.HTTPError as e:\n corpo = e.read().decode(\"utf-8\", \"replace\")[:300]\n print(\"\\n❌ A IA recusou (\" + str(e.code) + \"):\", corpo)\n if e.code in (400, 401, 403): print(\" A chave pode estar errada. Para trocar, apague o arquivo\", ARQ_CHAVE, \"e rode de novo.\")\n except Exception as e:\n print(\"\\n❌ Não consegui falar com a IA:\", e, \"\\n A organização ficou pronta; o PARA-IA.md pode ser colado em qualquer IA.\")\nabrir_pasta(saida)\nprint(\"PRONTO\")\n", "desc": "Escolha o PDF do processo: organiza (peças, datas, ordem cronológica, limpeza) e pede o RESUMO para uma IA grátis (Gemini, Groq, OpenRouter ou Ollama): em que pé está, linha do tempo com páginas, última decisão, prazos e pontos de atenção. A chave é pedida 1 vez e fica só no computador.", "quando": "2026-12-11T20:00:00Z"}, {"id": "pr-organizar_processo", "nome": "⚖️ Organizar processo (limpar + ordem cronológica)", "tipo": "py", "code": "# arquivo: organizar_processo.py\n# ⚖️ Organizar processo (limpar + ordem cronológica) — Escolha o PDF do processo (ou vários PDFs/.docx/.txt): separa cada peça, descobre o tipo (petição, laudo, decisão, sentença…) e a data, põe em ORDEM CRONOLÓGICA, tira rodapés/assinaturas/links sem cortar o texto, e copia o trecho decisivo de cada peça. Gera página com busca + PARA-IA.md (para a IA resumir gastando pouco).\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport re, json, zipfile, datetime, html as H\npypdf = garantir(\"pypdf\")\narqs = escolher(\"Escolha o processo (um ou vários PDFs, .txt, .docx)\", [(\"Processo\", \"*.pdf *.txt *.docx\"), (\"Todos\", \"*.*\")], varios=True)\nif not arqs:\n cands = sorted([os.path.join(DOWN, a) for a in os.listdir(DOWN) if a.lower().endswith(\".pdf\")], key=os.path.getmtime)\n if not cands: print(\"Não achei PDF em\", DOWN); print(\"PRONTO\"); sys.exit()\n arqs = [cands[-1]]; print(\"Usei o PDF mais novo:\", arqs[0])\n# ---------- 1. ler páginas ----------\npaginas = [] # {arq, n, texto}\nfor a in arqs:\n nome = os.path.basename(a)\n try:\n if a.lower().endswith(\".pdf\"):\n r = pypdf.PdfReader(a)\n for i, p in enumerate(r.pages, 1):\n paginas.append({\"arq\": nome, \"n\": i, \"texto\": p.extract_text() or \"\"})\n print(\" lido:\", nome, \"-\", len(r.pages), \"pág.\")\n elif a.lower().endswith(\".docx\"):\n x = zipfile.ZipFile(a).read(\"word/document.xml\").decode(\"utf-8\", \"replace\")\n x = re.sub(r\" \", \"\\n\", x); x = re.sub(r\" ]+>\", \"\", x)\n paginas.append({\"arq\": nome, \"n\": 1, \"texto\": H.unescape(x)}); print(\" lido:\", nome)\n else:\n paginas.append({\"arq\": nome, \"n\": 1, \"texto\": open(a, encoding=\"utf-8\", errors=\"replace\").read()}); print(\" lido:\", nome)\n except Exception as e:\n print(\" ! não consegui ler\", nome, \"-\", str(e)[:80])\nif not paginas: print(\"Nada para ler.\"); print(\"PRONTO\"); sys.exit()\nsem_texto = [p for p in paginas if len(p[\"texto\"].strip()) = 5 and n >= max(3, len(paginas) * 0.4)}\nsaiu = []\ndef limpar(t):\n fora = []\n linhas = []\n for l in t.splitlines():\n s = l.strip()\n if any(r.match(s) for r in LIXO) or s in repet: fora.append(s); continue\n linhas.append(l.rstrip())\n t = \"\\n\".join(linhas)\n t = re.sub(r\"(\\w)-\\n(\\w)\", r\"\\1\\2\", t) # palavra quebrada no fim da linha\n t = re.sub(r\"(? 1 else \"\")\n lista.append({\"i\": i, \"tipo\": tipo, \"data\": dt, \"quem\": quem, \"pg\": pg, \"texto\": limpo, \"trecho\": trecho(tipo, limpo).strip()})\nordem = sorted(lista, key=lambda x: (x[\"data\"] or datetime.datetime(9999, 1, 1), x[\"i\"]))\n# ---------- 5. salvar ----------\nbase = os.path.splitext(os.path.basename(arqs[0]))[0]\nsaida = os.path.join(DOWN, base + \"-organizado\"); os.makedirs(saida, exist_ok=True)\nfd = lambda d: d.strftime(\"%d/%m/%Y\") if d else \"sem data\"\nwith open(os.path.join(saida, \"TEXTO-LIMPO.txt\"), \"w\", encoding=\"utf-8\") as f:\n for x in ordem: f.write(\"\\n\\n==== %s — %s — %s ====\\n%s\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"], x[\"texto\"]))\nwith open(os.path.join(saida, \"O-QUE-SAIU.txt\"), \"w\", encoding=\"utf-8\") as f:\n f.write(\"Linhas tiradas (rodapés, assinaturas, links, cabeçalhos repetidos):\\n\\n\" + \"\\n\".join(sorted(set(saiu))))\nmd = [\"# Processo \" + (CNJ or base) + \" — índice cronológico\", \"\",\n \"Gerado sem IA. Os trechos abaixo são COPIADOS do processo (não são resumo). Para a IA: resuma usando só este material e cite a página entre colchetes.\", \"\",\n \"| Data | Peça | Onde |\", \"|---|---|---|\"] + [\"| %s | %s | %s |\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"]) for x in ordem] + [\"\"]\nfor x in ordem:\n if x[\"trecho\"]: md += [\"## %s — %s [%s]\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"]), x[\"trecho\"], \"\"]\nopen(os.path.join(saida, \"PARA-IA.md\"), \"w\", encoding=\"utf-8\").write(\"\\n\".join(md))\ncards = []\nfor x in ordem:\n cards.append(' %s · %s %s%s %s %s ' % (\n fd(x[\"data\"]), H.escape(x[\"tipo\"]), H.escape(x[\"pg\"]), (\" · \" + H.escape(x[\"quem\"][:50])) if x[\"quem\"] else \"\",\n (' Trecho decisivo (copiado do processo): %s ' % H.escape(x[\"trecho\"]).replace(\"\\n\", \" \")) if x[\"trecho\"] else \"\",\n H.escape(x[\"texto\"])))\navis = (' ⚠️ %d página(s) sem texto (escaneadas/foto) — precisam de OCR: %s ' % (len(sem_texto), \", \".join(\"%s p.%d\" % (p[\"arq\"], p[\"n\"]) for p in sem_texto[:30]))) if sem_texto else \"\"\npag = (' %s '\n ' html,body{overscroll-behavior:none}body{font:15px/1.5 system-ui;max-width:820px;margin:0 auto;padding:12px 16px 40px;background:#f6f7f9;color:#1d2330}'\n '@media(prefers-color-scheme:dark){body{background:#0f141b;color:#e6edf3}.d{background:#18202b!important}.tr{background:#1f2a1f!important}}'\n '.d{background:#fff;border:1px solid #ccd;border-radius:10px;margin:8px 0;padding:8px 10px}summary{cursor:pointer}small{opacity:.7}'\n 'pre{white-space:pre-wrap;overflow-wrap:anywhere;font:13px/1.5 system-ui;max-height:60vh;overflow:auto}.tr{background:#eef8ee;border-radius:8px;padding:8px;margin:8px 0;white-space:normal}'\n '.av{color:#a16207}input{width:100%%;padding:9px;border-radius:8px;border:1px solid #ccd;font-size:15px} '\n ' 📂 %s %d peça(s) em ordem cronológica · %d página(s) %s'\n ' %s'\n ' q.oninput=function(){var v=q.value.toLowerCase();document.querySelectorAll(\".d\").forEach(function(d){var t=d.textContent.toLowerCase();d.style.display=!v||t.indexOf(v)>=0?\"\":\"none\";if(v&&t.indexOf(v)>=0)d.open=true})} ') % (\n H.escape(CNJ or base), H.escape(\"Processo \" + (CNJ or base)), len(ordem), len(paginas), avis, \"\".join(cards))\nopen(os.path.join(saida, \"PROCESSO-ORGANIZADO.html\"), \"w\", encoding=\"utf-8\").write(pag)\nprint(\"\\nPeças achadas (em ordem):\")\nfor x in ordem: print(\" %s %-24s %s\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"]))\nif sem_texto: print(\"Atenção: %d página(s) sem texto (foto/escaneada).\" % len(sem_texto))\nprint(\"\\nTirei %d linha(s) de rodapé/assinatura (lista em O-QUE-SAIU.txt). O texto do processo não foi cortado.\" % len(saiu))\nprint(\"Pasta:\", saida)\nprint(\" PROCESSO-ORGANIZADO.html -> abrir e ler (com busca)\")\nprint(\" PARA-IA.md -> levar para a IA resumir gastando pouco\")\nprint(\" TEXTO-LIMPO.txt -> o processo inteiro limpo, em ordem\")\nabrir_pasta(saida)\nprint(\"PRONTO\")\n", "desc": "Escolha o PDF do processo (ou vários PDFs/.docx/.txt): separa cada peça, descobre o tipo (petição, laudo, decisão, sentença…) e a data, põe em ORDEM CRONOLÓGICA, tira rodapés/assinaturas/links sem cortar o texto, e copia o trecho decisivo de cada peça. Gera página com busca + PARA-IA.md (para a IA resumir gastando pouco).", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ".pdf,.docx,.txt"}, {"id": "pr-verificar_pc", "nome": "🩺 Verificar o computador", "tipo": "py", "code": "# arquivo: verificar_pc.py\n# 🩺 Verificar o computador — Mostra se tem Python, Node, npm e Git, e o espaço livre. Não muda nada.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport platform\nprint(\"== Verificando o aparelho ==\")\nprint(\"Sistema:\", platform.system(), platform.release())\nprint(\"Pasta de downloads:\", DOWN)\nfor nome, cmd in [(\"Python\", \"python\"), (\"Node\", \"node\"), (\"npm\", \"npm\"), (\"Git\", \"git\")]:\n cam = shutil.which(cmd) or (shutil.which(\"py\") if cmd == \"python\" else None)\n if not cam:\n print(\" FALTA \", nome); continue\n try:\n v = subprocess.run([cam, \"--version\"], capture_output=True, text=True, timeout=20, shell=False).stdout.strip() or \"?\"\n except Exception as e:\n v = \"achei, mas não respondeu (\" + str(e)[:60] + \")\"\n print(\" OK \", nome.ljust(7), v.splitlines()[0] if v else \"\")\ntry:\n t, u, l = shutil.disk_usage(CASA)\n print(\"Espaço livre: %.1f GB de %.1f GB\" % (l / 1e9, t / 1e9))\nexcept Exception: pass\nprint(\"\\nO que FALTA dá para instalar de graça:\")\nprint(\" Node (para converter projetos da Replit): https://nodejs.org\")\nprint(\" Git: https://git-scm.com\")\nprint(\"PRONTO\")\n", "desc": "Mostra se tem Python, Node, npm e Git, e o espaço livre. Não muda nada.", "quando": "2026-12-10T22:50:00Z", "onde": "pc", "aceita": ""}, {"id": "pr-raio_x_projeto", "nome": "🔎 Raio-X do projeto (rotas, pontes, plano)", "tipo": "py", "code": "# arquivo: raio_x_projeto.py\n# 🔎 Raio-X do projeto (rotas, pontes, plano) — Escolha o .zip da Replit: mostra as telas, o que o app chama no servidor, o que está quebrado, as \"pontes\" para IA, modelos antigos e se o PLANO/manual da Replit confere com o código. Gera RAIO-X.md para levar à IA.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport re, zipfile, glob\nTEXTO = (\".ts\", \".tsx\", \".js\", \".jsx\", \".mjs\", \".cjs\", \".py\", \".md\", \".json\", \".html\", \".htm\", \".txt\", \".vue\")\nPULAR = re.compile(r\"(^|/)(node_modules|dist|build|\\.git|\\.cache|\\.next|coverage|attached_assets)(/|$)\")\ndef pegar_projeto(titulo):\n \"\"\"Escolhe o .zip (ou a pasta) do projeto. Devolve (nome, {caminho: texto}, pasta_ou_None).\"\"\"\n z = escolher(titulo + \" — escolha o .zip (Cancelar = escolher pasta)\", [(\"ZIP\", \"*.zip\")])\n pasta = None\n if not z:\n pasta = escolher(\"Ou escolha a PASTA do projeto\", pasta=True)\n if not z and not pasta:\n zs = sorted(glob.glob(os.path.join(DOWN, \"*.zip\")), key=os.path.getmtime)\n if not zs: print(\"Não achei .zip em\", DOWN); print(\"PRONTO\"); sys.exit()\n z = zs[-1]; print(\"Usei o .zip mais novo:\", z)\n arqs = {}\n if z:\n nome = os.path.splitext(os.path.basename(z))[0]\n with zipfile.ZipFile(z) as zz:\n ns = [n for n in zz.namelist() if not n.endswith(\"/\")]\n raiz = ns[0].split(\"/\")[0] + \"/\" if ns and all(\"/\" in n and n.split(\"/\")[0] == ns[0].split(\"/\")[0] for n in ns) else \"\"\n for n in ns:\n c = n[len(raiz):]\n if c and c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = zz.read(n).decode(\"utf-8\", \"replace\")\n except Exception: pass\n else:\n nome = os.path.basename(pasta.rstrip(\"/\\\\\"))\n for r, ds, fs in os.walk(pasta):\n for f in fs:\n c = os.path.relpath(os.path.join(r, f), pasta).replace(\"\\\\\", \"/\")\n if c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = open(os.path.join(r, f), encoding=\"utf-8\", errors=\"replace\").read()\n except Exception: pass\n print(\"Projeto:\", nome, \"-\", len(arqs), \"arquivo(s) de código/texto\")\n return nome, arqs, (z or pasta)\ndef linha_de(texto, pos): return texto.count(\"\\n\", 0, pos) + 1\n\nimport json, html as H\nnome, A, origem = pegar_projeto(\"Raio-X do projeto\")\nehServ = lambda c: bool(re.search(r\"(^|/)(server|api|backend|functions)/\", c)) or c.startswith((\"server.\", \"index.\")) and not c.endswith((\".tsx\", \".jsx\", \".md\"))\ncod = {c: t for c, t in A.items() if not c.endswith((\".md\", \".txt\", \".json\", \".html\", \".htm\"))}\n# 1) telas (rotas do app)\ntelas = []\nfor c, t in cod.items():\n if ehServ(c): continue\n for m in re.finditer(r\"\"\"\\bpath\\s*[:=]\\s*\\{?\\s*[\"'`](/[^\"'`\\s]*)[\"'`]\"\"\", t):\n if not m.group(1).startswith(\"/api\"): telas.append((m.group(1), c, linha_de(t, m.start())))\n# 2) chamadas do app ao servidor\nRE_CH = [r\"\"\"fetch\\(\\s*[`'\"](/[^`'\"?]*)\"\"\", r\"\"\"apiRequest\\(\\s*[\"'`](?:GET|POST|PUT|PATCH|DELETE)[\"'`]\\s*,\\s*[`'\"](/[^`'\"?]*)\"\"\",\n r\"\"\"apiRequest\\(\\s*[`'\"](/[^`'\"?]*)\"\"\", r\"\"\"axios\\.(?:get|post|put|patch|delete)\\(\\s*[`'\"](/[^`'\"?]*)\"\"\", r\"\"\"queryKey:\\s*\\[\\s*[`'\"](/api[^`'\"?]*)\"\"\"]\nchamadas = []\nfor c, t in cod.items():\n if ehServ(c): continue\n for r in RE_CH:\n for m in re.finditer(r, t): chamadas.append((m.group(1), c, linha_de(t, m.start())))\n# 3) rotas do servidor e \"pontes\" (o servidor chama outro site)\nservidor, pontes = [], []\nfor c, t in cod.items():\n defs = [(m.start(), m.group(1).upper(), m.group(2)) for m in re.finditer(r\"\"\"\\b(?:app|router|server|api|r)\\.(get|post|put|patch|delete|all)\\(\\s*[\"'`](/[^\"'`]*)\"\"\", t)]\n defs += [(m.start(), \"ROTA\", m.group(1)) for m in re.finditer(r\"\"\"@\\w+\\.route\\(\\s*[\"'](/[^\"']*)\"\"\", t)]\n for p, met, rota in defs: servidor.append((met, rota, c, linha_de(t, p)))\n for m in re.finditer(r\"\"\"https?://[A-Za-z0-9.\\-]+(?::\\d+)?(?:/[^\\s\"'`)<>]*)?\"\"\", t):\n url = m.group(0)\n if re.search(r\"(localhost|127\\.0\\.0\\.1|example\\.com|w3\\.org|schema\\.org|github\\.com/.+/(issues|blob))\", url): continue\n if not re.search(r\"(fetch|axios|request|https?\\.get|post|url|endpoint|base)\", t[max(0, m.start() - 160):m.start()], re.I): continue\n antes = [d for d in defs if d[0] %s \" % H.escape(l[3:]) if l.startswith(\"## \") else \" %s \" % H.escape(l[2:]) if l.startswith(\"# \") else \" %s \" % H.escape(l) for l in md if l)\nopen(os.path.join(saida, \"RAIO-X.html\"), \"w\", encoding=\"utf-8\").write(' Raio-X %s body{font:15px/1.5 system-ui;max-width:760px;margin:0 auto;padding:14px 16px;overflow-wrap:anywhere}h2{font-size:17px;margin-top:20px;border-bottom:1px solid #ccc} %s' % (H.escape(nome), corpo))\nprint(\"\\nResumo:\")\nprint(\" telas: %d | chamadas: %d | rotas no servidor: %d\" % (len(set(telas)), len(chamadas), len(servidor)))\nprint(\" ❌ chamadas sem rota: %d | 🌉 pontes: %d | ⚠️ modelos antigos: %d | ❌ imports quebrados: %d\" % (len(quebradas), len(pontes), sum(1 for m in modelos if m[1]), len(quebrados)))\nif planos: print(\" plano confere: %d de %d itens\" % (sum(1 for p in planos if p[3]), len(planos)))\nprint(\"Relatório em:\", saida, \"(RAIO-X.html para ler, RAIO-X.md para levar à IA)\")\nabrir_pasta(saida)\nprint(\"PRONTO\")\n", "desc": "Escolha o .zip da Replit: mostra as telas, o que o app chama no servidor, o que está quebrado, as \"pontes\" para IA, modelos antigos e se o PLANO/manual da Replit confere com o código. Gera RAIO-X.md para levar à IA.", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ".zip"}, {"id": "pr-pasta_replit", "nome": "🗂 Raio-X da pasta da Replit (o que presta e o que é lixo)", "tipo": "py", "code": "# arquivo: pasta_replit.py\n# 🗂 Raio-X da pasta da Replit (o que presta e o que é lixo) — Escolha a pasta ou o .zip gigante que você baixou da Replit: mostra quanto é lixo (node_modules, .pythonlibs, .cache…), acha APKs e scripts Python que fazem APK, as skills e a memória da IA (replit.md), e junta numa linha do tempo TODOS os textos que você colou para a Replit. Guarda só o essencial num .zip pequeno. Não apaga nada.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport zipfile, re, datetime, html as H\nLIXO = re.compile(r\"(^|/)(node_modules|\\.pythonlibs|\\.cache|\\.upm|__pycache__|\\.npm|\\.venv|venv|site-packages|\\.git|dist|build|\\.next|\\.gradle|\\.expo|coverage)(/|$)\")\nz = escolher(\"Escolha o .zip baixado da Replit (Cancelar = escolher a pasta)\", [(\"ZIP\", \"*.zip\")])\npasta = None if z else escolher(\"Escolha a PASTA baixada da Replit\", pasta=True)\nif not z and not pasta:\n import glob\n zs = sorted(glob.glob(os.path.join(DOWN, \"*.zip\")), key=os.path.getmtime)\n if not zs: print(\"Não achei .zip em\", DOWN); print(\"PRONTO\"); sys.exit()\n z = zs[-1]; print(\"Usei o .zip mais novo:\", z)\nitens = [] # (caminho, tamanho)\nif z:\n zz = zipfile.ZipFile(z); nome = os.path.splitext(os.path.basename(z))[0]\n for i in zz.infolist():\n if not i.is_dir(): itens.append((i.filename, i.file_size))\n ler = lambda c: zz.read(c)\nelse:\n nome = os.path.basename(pasta.rstrip(\"/\\\\\"))\n for r, ds, fs in os.walk(pasta):\n rel = os.path.relpath(r, pasta).replace(\"\\\\\", \"/\")\n if LIXO.search(rel + \"/\"): # não entra nas pastas de lixo, só soma o tamanho\n tot = 0\n for r2, _, f2 in os.walk(r):\n for f in f2:\n try: tot += os.path.getsize(os.path.join(r2, f))\n except OSError: pass\n itens.append((rel + \"/(pasta inteira)\", tot)); ds[:] = []; continue\n for f in fs:\n c = os.path.join(r, f)\n try: itens.append((os.path.relpath(c, pasta).replace(\"\\\\\", \"/\"), os.path.getsize(c)))\n except OSError: pass\n ler = lambda c: open(os.path.join(pasta, c), \"rb\").read()\nprint(\"Arquivos:\", len(itens), \"| tamanho total: %.1f MB\" % (sum(t for _, t in itens) / 1e6))\nCAT = [\n (\"🗑 Lixo (pode apagar — o app baixa de novo)\", lambda c: LIXO.search(c)),\n (\"📦 APK / EXE achados\", lambda c: c.lower().endswith((\".apk\", \".aab\", \".exe\", \".msi\"))),\n (\"💬 Seus pedidos para a Replit (textos colados)\", lambda c: \"attached_assets/\" in c and c.lower().endswith((\".txt\", \".md\"))),\n (\"🖼 Imagens e arquivos que você mandou\", lambda c: \"attached_assets/\" in c),\n (\"🧠 Skills (instruções da IA)\", lambda c: \"/skills/\" in \"/\" + c.lower() or \"skill\" in c.lower().split(\"/\")[-1]),\n (\"🤖 Estado do agente da Replit\", lambda c: c.startswith((\".local/\", \".agents/\", \".replit-agent\")) or \"/.local/state/\" in c),\n (\"📘 Manuais / memória da IA (.md)\", lambda c: c.lower().endswith(\".md\") or c.split(\"/\")[-1].lower() in (\"replit.md\", \"claude.md\", \"gemini.md\", \"agents.md\")),\n (\"🐍 Scripts Python\", lambda c: c.lower().endswith(\".py\")),\n (\"🗣 Voz / TTS\", lambda c: re.search(r\"tts|voz|voice|speech\", c, re.I)),\n (\"⚙️ Configuração do projeto\", lambda c: c.split(\"/\")[-1] in (\".replit\", \"replit.nix\", \"package.json\", \"pyproject.toml\", \"requirements.txt\", \"vite.config.ts\", \"tsconfig.json\", \"capacitor.config.json\", \"buildozer.spec\")),\n (\"💻 Código do app\", lambda c: re.search(r\"\\.(tsx?|jsx?|mjs|cjs|html?|css|json|kt|java|xml|gradle)$\", c, re.I)),\n (\"❔ Outros\", lambda c: True)]\ngrupos = {n: [] for n, _ in CAT}\nfor c, t in itens:\n for n, f in CAT:\n if f(c): grupos[n].append((c, t)); break\n# scripts que fazem APK\nfazApk = []\nfor c, t in grupos[\"🐍 Scripts Python\"]:\n try:\n s = ler(c).decode(\"utf-8\", \"replace\")\n if re.search(r\"apksigner|zipalign|aapt|keystore|buildozer|AndroidManifest|\\.apk\\b|jarsigner|p4a|python-for-android\", s, re.I): fazApk.append(c)\n except Exception: pass\n# linha do tempo dos pedidos (o nome tem a hora: Pasted-...-1733750000000_...)\npedidos = []\nfor c, t in grupos[\"💬 Seus pedidos para a Replit (textos colados)\"]:\n m = re.search(r\"(1[6-9]\\d{11})\", c)\n quando = datetime.datetime.fromtimestamp(int(m.group(1)) / 1000) if m else None\n try: txt = ler(c).decode(\"utf-8\", \"replace\")\n except Exception: txt = \"\"\n pedidos.append((quando, c, txt))\npedidos.sort(key=lambda x: (x[0] or datetime.datetime(1970, 1, 1), x[1]))\n# ---------- salvar ----------\nsaida = os.path.join(DOWN, nome + \"-raio-x-replit\"); os.makedirs(saida, exist_ok=True)\nmb = lambda l: sum(t for _, t in l) / 1e6\nwith open(os.path.join(saida, \"PEDIDOS-REPLIT.md\"), \"w\", encoding=\"utf-8\") as f:\n f.write(\"# O que você pediu para a Replit (em ordem)\\n\\n\")\n for q, c, txt in pedidos: f.write(\"## %s — %s\\n\\n%s\\n\\n\" % (q.strftime(\"%d/%m/%Y %H:%M\") if q else \"sem data\", c.split(\"/\")[-1], txt.strip()[:20000]))\nLEVAR = [\"📦 APK / EXE achados\", \"💬 Seus pedidos para a Replit (textos colados)\", \"🧠 Skills (instruções da IA)\", \"🤖 Estado do agente da Replit\",\n \"📘 Manuais / memória da IA (.md)\", \"🐍 Scripts Python\", \"🗣 Voz / TTS\", \"⚙️ Configuração do projeto\", \"💻 Código do app\", \"🖼 Imagens e arquivos que você mandou\"]\ness = os.path.join(saida, nome + \"-essencial.zip\"); n = 0; pulados = 0\nwith zipfile.ZipFile(ess, \"w\", zipfile.ZIP_DEFLATED) as out:\n for g in LEVAR:\n for c, t in grupos[g]:\n if c.endswith(\"(pasta inteira)\"): continue\n if t > 25e6 and not c.lower().endswith((\".apk\", \".exe\")): pulados += 1; continue\n try: out.writestr(c, ler(c)); n += 1\n except Exception: pulados += 1\nlinhas = []\nfor g, _ in CAT:\n l = grupos[g]\n if not l: continue\n linhas.append(\" %s %d arquivo(s) · %.1f MB \" % (H.escape(g), len(l), mb(l)))\n mostrar = sorted(l, key=lambda x: -x[1])[:60] if g.startswith(\"🗑\") else l[:200]\n linhas.append(\" \" + \"\".join(\" %s %.0f KB %s \" % (H.escape(c), t / 1024, \" 🔧 faz APK \" if c in fazApk else \"\") for c, t in mostrar) + (\" … \" if len(l) > len(mostrar) else \"\") + \" \")\npag = (' Raio-X da pasta '\n ' html,body{overscroll-behavior:none}body{font:15px/1.5 system-ui;max-width:860px;margin:0 auto;padding:12px 16px 40px;overflow-wrap:anywhere}h2{font-size:16px;margin-top:20px}small{opacity:.65;font-weight:normal}li{font-size:13px} '\n ' 🗂 Raio-X da pasta: %s %.1f MB no total · %.1f MB é lixo (pacotes que o app baixa de novo). '\n ' 📦 %s tem só o que importa (%d arquivos). 💬 PEDIDOS-REPLIT.md tem os %d textos que você colou para a Replit, em ordem de data. %s') % (\n H.escape(nome), sum(t for _, t in itens) / 1e6, mb(grupos[CAT[0][0]]), H.escape(os.path.basename(ess)), n, len(pedidos), \"\".join(linhas))\nopen(os.path.join(saida, \"RAIO-X-PASTA.html\"), \"w\", encoding=\"utf-8\").write(pag)\nprint(\"\\nO que tem na pasta:\")\nfor g, _ in CAT:\n if grupos[g]: print(\" %-48s %5d arq. %8.1f MB\" % (g, len(grupos[g]), mb(grupos[g])))\nif fazApk: print(\"\\n🔧 Scripts que fazem APK:\", *fazApk, sep=\"\\n \")\nif grupos[\"📦 APK / EXE achados\"]: print(\"\\n📦 APK/EXE dentro da pasta:\", *(\"%s (%.0f KB)\" % (c, t / 1024) for c, t in grupos[\"📦 APK / EXE achados\"]), sep=\"\\n \")\nprint(\"\\nGuardei só o essencial em:\", ess, \"(%d arquivos%s)\" % (n, \", %d grandes demais ficaram de fora\" % pulados if pulados else \"\"))\nprint(\"Nada foi apagado. A pasta original está intacta.\")\nabrir_pasta(saida)\nprint(\"PRONTO\")\n", "desc": "Escolha a pasta ou o .zip gigante que você baixou da Replit: mostra quanto é lixo (node_modules, .pythonlibs, .cache…), acha APKs e scripts Python que fazem APK, as skills e a memória da IA (replit.md), e junta numa linha do tempo TODOS os textos que você colou para a Replit. Guarda só o essencial num .zip pequeno. Não apaga nada.", "quando": "2026-12-10T22:40:00Z", "onde": "ambos", "aceita": ".zip"}, {"id": "pr-trocar_gemini", "nome": "🔁 Trocar o Gemini antigo", "tipo": "py", "code": "# arquivo: trocar_gemini.py\n# 🔁 Trocar o Gemini antigo — Faz uma CÓPIA do projeto trocando modelos velhos (gemini-pro, 1.5, 2.0…) pelo novo. Avisa se usa o SDK antigo. O original fica intacto.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport re, zipfile, glob\nTEXTO = (\".ts\", \".tsx\", \".js\", \".jsx\", \".mjs\", \".cjs\", \".py\", \".md\", \".json\", \".html\", \".htm\", \".txt\", \".vue\")\nPULAR = re.compile(r\"(^|/)(node_modules|dist|build|\\.git|\\.cache|\\.next|coverage|attached_assets)(/|$)\")\ndef pegar_projeto(titulo):\n \"\"\"Escolhe o .zip (ou a pasta) do projeto. Devolve (nome, {caminho: texto}, pasta_ou_None).\"\"\"\n z = escolher(titulo + \" — escolha o .zip (Cancelar = escolher pasta)\", [(\"ZIP\", \"*.zip\")])\n pasta = None\n if not z:\n pasta = escolher(\"Ou escolha a PASTA do projeto\", pasta=True)\n if not z and not pasta:\n zs = sorted(glob.glob(os.path.join(DOWN, \"*.zip\")), key=os.path.getmtime)\n if not zs: print(\"Não achei .zip em\", DOWN); print(\"PRONTO\"); sys.exit()\n z = zs[-1]; print(\"Usei o .zip mais novo:\", z)\n arqs = {}\n if z:\n nome = os.path.splitext(os.path.basename(z))[0]\n with zipfile.ZipFile(z) as zz:\n ns = [n for n in zz.namelist() if not n.endswith(\"/\")]\n raiz = ns[0].split(\"/\")[0] + \"/\" if ns and all(\"/\" in n and n.split(\"/\")[0] == ns[0].split(\"/\")[0] for n in ns) else \"\"\n for n in ns:\n c = n[len(raiz):]\n if c and c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = zz.read(n).decode(\"utf-8\", \"replace\")\n except Exception: pass\n else:\n nome = os.path.basename(pasta.rstrip(\"/\\\\\"))\n for r, ds, fs in os.walk(pasta):\n for f in fs:\n c = os.path.relpath(os.path.join(r, f), pasta).replace(\"\\\\\", \"/\")\n if c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = open(os.path.join(r, f), encoding=\"utf-8\", errors=\"replace\").read()\n except Exception: pass\n print(\"Projeto:\", nome, \"-\", len(arqs), \"arquivo(s) de código/texto\")\n return nome, arqs, (z or pasta)\ndef linha_de(texto, pos): return texto.count(\"\\n\", 0, pos) + 1\n\nNOVO = \"gemini-3.8-flash\" # >\", cmd); return subprocess.run(cmd, cwd=raiz, shell=True).returncode\nif roda(\"npm install --no-audit --no-fund\") != 0: print(\"\\nO npm install deu erro (veja acima).\"); print(\"PRONTO\"); sys.exit()\n# o build da Replit às vezes dá erro só na parte do servidor; a pasta das telas sai mesmo assim\nif \"build\" in scripts: roda(\"npm run build\")\nelse: roda(\"npx --yes vite build\")\ncands = [d for d in [os.path.join(raiz, \"dist\", \"public\"), os.path.join(raiz, \"dist\"), os.path.join(raiz, \"client\", \"dist\"), os.path.join(raiz, \"build\")] if os.path.exists(os.path.join(d, \"index.html\"))]\nif not cands: print(\"\\nNão saiu a pasta com index.html. O erro está acima.\"); print(\"PRONTO\"); sys.exit()\ndestino = os.path.join(DOWN, nome + \"-html\")\nif os.path.exists(destino): shutil.rmtree(destino)\nshutil.copytree(cands[0], destino)\nprint(\"\\nPronto! Versão HTML em:\", destino)\nprint(\"Lembrete: o que vinha do servidor da Replit (banco, login, /api) não vem junto.\")\nabrir_pasta(destino)\nprint(\"PRONTO\")\n", "desc": "Escolha o .zip da Replit: ele instala, monta e entrega a pasta em HTML. Precisa do Node.", "quando": "2026-12-10T22:50:00Z", "onde": "pc", "aceita": ""}, {"id": "pr-organizar_downloads", "nome": "🗂 Organizar a pasta Downloads", "tipo": "py", "code": "# arquivo: organizar_downloads.py\n# 🗂 Organizar a pasta Downloads — Separa os arquivos em pastas (PDFs, Imagens, Documentos…). Não apaga nada e dá para desfazer.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport json\nGRUPOS = {\n \"PDFs\": \".pdf\", \"Imagens\": \".jpg .jpeg .png .gif .webp .heic .bmp .svg\",\n \"Documentos\": \".doc .docx .odt .rtf .txt .md\", \"Planilhas\": \".xls .xlsx .ods .csv\",\n \"Compactados\": \".zip .rar .7z .tar .gz\", \"Programas\": \".exe .msi .apk .bat\",\n \"Audio e Video\": \".mp3 .ogg .opus .m4a .wav .mp4 .mkv .webm .mov\",\n \"Paginas e Codigo\": \".html .htm .js .css .json .py .ts .tsx\",\n}\nPULA = (\".crdownload\", \".part\", \".tmp\", \".download\")\npasta = escolher(\"Qual pasta organizar? (Cancelar = Downloads)\", pasta=True) or DOWN\nprint(\"Organizando:\", pasta)\nlog, n = [], 0\nfor nome in sorted(os.listdir(pasta)):\n cam = os.path.join(pasta, nome)\n if not os.path.isfile(cam) or nome.startswith(\"_organizador\") or nome.lower().endswith(PULA): continue\n ext = os.path.splitext(nome)[1].lower()\n grupo = next((g for g, e in GRUPOS.items() if ext and ext in e.split()), \"Outros\")\n dest_dir = os.path.join(pasta, grupo); os.makedirs(dest_dir, exist_ok=True)\n dest = os.path.join(dest_dir, nome); i = 2\n while os.path.exists(dest):\n b, e = os.path.splitext(nome); dest = os.path.join(dest_dir, \"%s (%d)%s\" % (b, i, e)); i += 1\n shutil.move(cam, dest); log.append([cam, dest]); n += 1\n print(\" ->\", grupo + \"/\", os.path.basename(dest))\nwith open(os.path.join(pasta, \"_organizador_log.json\"), \"w\", encoding=\"utf-8\") as f:\n json.dump(log, f, ensure_ascii=False, indent=1)\nprint(\"\\n%d arquivo(s) guardados em pastas. Nada foi apagado.\" % n)\nprint(\"Para voltar como estava: receita 'Desfazer organização'.\")\nabrir_pasta(pasta)\nprint(\"PRONTO\")\n", "desc": "Separa os arquivos em pastas (PDFs, Imagens, Documentos…). Não apaga nada e dá para desfazer.", "quando": "2026-12-10T22:50:00Z", "onde": "pc", "aceita": ""}, {"id": "pr-desfazer_organizar", "nome": "↩️ Desfazer organização", "tipo": "py", "code": "# arquivo: desfazer_organizar.py\n# ↩️ Desfazer organização — Volta os arquivos para onde estavam antes do \"Organizar\".\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport json\npasta = escolher(\"Qual pasta voltar como era? (Cancelar = Downloads)\", pasta=True) or DOWN\narq = os.path.join(pasta, \"_organizador_log.json\")\nif not os.path.exists(arq):\n print(\"Não achei o registro da organização nesta pasta:\", pasta); print(\"PRONTO\"); sys.exit()\nlog = json.load(open(arq, encoding=\"utf-8\")); n = 0\nfor orig, dest in reversed(log):\n if os.path.exists(dest) and not os.path.exists(orig):\n shutil.move(dest, orig); n += 1\nfor g in set(os.path.dirname(d) for _, d in log):\n try: os.rmdir(g)\n except OSError: pass\nos.rename(arq, arq + \".usado\")\nprint(\"%d arquivo(s) voltaram para o lugar.\" % n)\nprint(\"PRONTO\")\n", "desc": "Volta os arquivos para onde estavam antes do \"Organizar\".", "quando": "2026-12-10T22:50:00Z", "onde": "pc", "aceita": ""}, {"id": "pr-achar_repetidos", "nome": "👯 Achar arquivos repetidos", "tipo": "py", "code": "# arquivo: achar_repetidos.py\n# 👯 Achar arquivos repetidos — Lista os arquivos iguais e quanto espaço dá para liberar. Não apaga nada.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport hashlib\npasta = escolher(\"Em qual pasta procurar repetidos? (Cancelar = Downloads)\", pasta=True) or DOWN\nprint(\"Procurando repetidos em:\", pasta, \"(não apago nada)\")\npor_tam = {}\nfor raiz, dirs, arqs in os.walk(pasta):\n dirs[:] = [d for d in dirs if not d.startswith(\".\")]\n for a in arqs:\n c = os.path.join(raiz, a)\n try: por_tam.setdefault(os.path.getsize(c), []).append(c)\n except OSError: pass\ngrupos = []\nfor tam, lista in por_tam.items():\n if len(lista) 1]\ngrupos.sort(key=lambda x: -x[0] * (len(x[1]) - 1))\ntotal = sum(t * (len(g) - 1) for t, g in grupos)\nlinhas = [\"REPETIDOS em %s — dá para liberar %.1f MB\" % (pasta, total / 1e6), \"\"]\nfor t, g in grupos:\n linhas.append(\"%.2f MB x%d:\" % (t / 1e6, len(g)))\n linhas += [\" \" + c for c in g]; linhas.append(\"\")\nrel = os.path.join(pasta, \"_repetidos.txt\")\nopen(rel, \"w\", encoding=\"utf-8\").write(\"\\n\".join(linhas))\nprint(\"\\n\".join(linhas[:40]))\nprint(\"%d grupo(s) de repetidos. Lista completa em: %s\" % (len(grupos), rel))\nprint(\"PRONTO\")\n", "desc": "Lista os arquivos iguais e quanto espaço dá para liberar. Não apaga nada.", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ""}, {"id": "pr-juntar_pdfs", "nome": "📎 Juntar PDFs", "tipo": "py", "code": "# arquivo: juntar_pdfs.py\n# 📎 Juntar PDFs — Escolha vários PDFs e eles viram um só (na ordem do nome).\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport datetime\npypdf = garantir(\"pypdf\")\narqs = escolher(\"Escolha os PDFs para juntar (na ordem do nome)\", [(\"PDF\", \"*.pdf\")], varios=True)\nif not arqs:\n pj = os.path.join(DOWN, \"Juntar\")\n os.makedirs(pj, exist_ok=True)\n arqs = [os.path.join(pj, a) for a in os.listdir(pj) if a.lower().endswith(\".pdf\")]\n if not arqs:\n print(\"Ponha os PDFs na pasta\", pj, \"e rode de novo.\"); print(\"PRONTO\"); sys.exit()\narqs = sorted(arqs, key=lambda c: os.path.basename(c).lower())\nw = pypdf.PdfWriter(); pags = 0\nfor c in arqs:\n try:\n r = pypdf.PdfReader(c)\n for p in r.pages: w.add_page(p); pags += 1\n print(\" +\", os.path.basename(c), \"(%d pág.)\" % len(r.pages))\n except Exception as e:\n print(\" ! pulei\", os.path.basename(c), \"-\", str(e)[:80])\nsaida = os.path.join(os.path.dirname(arqs[0]), \"juntado_\" + datetime.datetime.now().strftime(\"%Y%m%d_%H%M\") + \".pdf\")\nwith open(saida, \"wb\") as f: w.write(f)\nprint(\"\\nJuntei %d arquivo(s), %d página(s): %s\" % (len(arqs), pags, saida))\nabrir_pasta(os.path.dirname(saida))\nprint(\"PRONTO\")\n", "desc": "Escolha vários PDFs e eles viram um só (na ordem do nome).", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ".pdf"}, {"id": "pr-pdf_para_texto", "nome": "📄 PDF para texto", "tipo": "py", "code": "# arquivo: pdf_para_texto.py\n# 📄 PDF para texto — Tira o texto do PDF e salva um .txt do lado, com o número de cada página.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\npypdf = garantir(\"pypdf\")\narq = escolher(\"Escolha o PDF\", [(\"PDF\", \"*.pdf\")])\nif not arq:\n pdfs = sorted([os.path.join(DOWN, a) for a in os.listdir(DOWN) if a.lower().endswith(\".pdf\")], key=os.path.getmtime)\n if not pdfs: print(\"Não achei PDF em\", DOWN); print(\"PRONTO\"); sys.exit()\n arq = pdfs[-1]; print(\"Usei o PDF mais novo:\", arq)\nr = pypdf.PdfReader(arq); partes, vazias = [], 0\nfor i, p in enumerate(r.pages, 1):\n t = (p.extract_text() or \"\").strip()\n if not t: vazias += 1\n partes.append(\"[p. %d]\\n%s\" % (i, t))\nsaida = os.path.splitext(arq)[0] + \".txt\"\nopen(saida, \"w\", encoding=\"utf-8\").write(\"\\n\\n\".join(partes))\nprint(\"%d página(s) -> %s\" % (len(r.pages), saida))\nif vazias: print(\"Atenção: %d página(s) sem texto (são foto/escaneadas — precisam de OCR).\" % vazias)\nprint(\"PRONTO\")\n", "desc": "Tira o texto do PDF e salva um .txt do lado, com o número de cada página.", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ".pdf"}]; /* 15/12: 🧰 Arrumar ferramentas (versão pronta) */ (function(){var r={"id": "pr-arrumar_ferramentas", "nome": "🧰 Arrumar ferramentas (versão pronta)", "tipo": "py", "onde": "ambos", "aceita": ".zip", "desc": "Projeto com muitas ferramentas HTML (ou o que o 🧩 Montar criou): tira as igualzinhas, fica só a versão mais nova de cada (TSX A/B/C → a C), dá o nome de dentro ao \"download (3)\" e cria a pasta versao-pronta/ limpa: index com cartões + ferramentas/. Nada é apagado do projeto.", "code": "# arquivo: arrumar_ferramentas.py\n# 🧰 Arrumar ferramentas (versão pronta) — Escolha o .zip do projeto com muitas ferramentas HTML (ou o que o 🧩 Montar criou): tira as igualzinhas, fica só a versão mais nova de cada (TSX A/B/C → a C), dá o nome de dentro ao \"download (3)\" e cria a pasta versao-pronta/ limpa (index com cartões + ferramentas/). Nada é apagado.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport re, zipfile, glob\nTEXTO = (\".ts\", \".tsx\", \".js\", \".jsx\", \".mjs\", \".cjs\", \".py\", \".md\", \".json\", \".html\", \".htm\", \".txt\", \".vue\")\nPULAR = re.compile(r\"(^|/)(node_modules|dist|build|\\.git|\\.cache|\\.next|coverage|attached_assets)(/|$)\")\ndef pegar_projeto(titulo):\n \"\"\"Escolhe o .zip (ou a pasta) do projeto. Devolve (nome, {caminho: texto}, pasta_ou_None).\"\"\"\n z = escolher(titulo + \" — escolha o .zip (Cancelar = escolher pasta)\", [(\"ZIP\", \"*.zip\")])\n pasta = None\n if not z:\n pasta = escolher(\"Ou escolha a PASTA do projeto\", pasta=True)\n if not z and not pasta:\n zs = sorted(glob.glob(os.path.join(DOWN, \"*.zip\")), key=os.path.getmtime)\n if not zs: print(\"Não achei .zip em\", DOWN); print(\"PRONTO\"); sys.exit()\n z = zs[-1]; print(\"Usei o .zip mais novo:\", z)\n arqs = {}\n if z:\n nome = os.path.splitext(os.path.basename(z))[0]\n with zipfile.ZipFile(z) as zz:\n ns = [n for n in zz.namelist() if not n.endswith(\"/\")]\n raiz = ns[0].split(\"/\")[0] + \"/\" if ns and all(\"/\" in n and n.split(\"/\")[0] == ns[0].split(\"/\")[0] for n in ns) else \"\"\n for n in ns:\n c = n[len(raiz):]\n if c and c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = zz.read(n).decode(\"utf-8\", \"replace\")\n except Exception: pass\n else:\n nome = os.path.basename(pasta.rstrip(\"/\\\\\"))\n for r, ds, fs in os.walk(pasta):\n for f in fs:\n c = os.path.relpath(os.path.join(r, f), pasta).replace(\"\\\\\", \"/\")\n if c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = open(os.path.join(r, f), encoding=\"utf-8\", errors=\"replace\").read()\n except Exception: pass\n print(\"Projeto:\", nome, \"-\", len(arqs), \"arquivo(s) de código/texto\")\n return nome, arqs, (z or pasta)\ndef linha_de(texto, pos): return texto.count(\"\\n\", 0, pos) + 1\n\nimport json, hashlib, html as H\nnome, A, origem = pegar_projeto(\"Arrumar ferramentas (versão pronta)\")\nMOLDE = ' \\n \\n __TITULO__"
- Usa: 🤖 IA, 📝 Word, 🗜 ZIP, 🧮 Cálculo judicial, 📲 Instalável (PWA)
- Fala com: generativelanguage.googleapis.com, api.groq.com, openrouter.ai, api.openai.com, nodejs.org, git-scm.com
- Algumas funções: esc, pintar, semChiclete, abrir, fechar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### s n html height overflow hidden overscroll behavior auto body position fixed inset overflow y auto overflow x hidden overscroll behavior contain body font 15px system ui max width 820px margin auto padding 12px 16px 40px background f6f7f9 color 1d2330 n media prefers color scheme dark body background 0f141b color e6edf3 d background 18202b important tr background 1f2a1f important n d background fff border 1px solid ccd border radius 10px margin 8px padding 8px 10px summary cursor pointer small opacity n pre white space pre wrap overflow wrap anywhere font 13px system ui max height 60vh overflow auto tr background eef8ee border radius 8px padding 8px margin 8px white space normal n av color a16207 input width padding 9px border radius 8px border 1px solid ccd font size 15px n s d peça s em ordem cronológica d página s s n s n q oninput function var v q value tolowercase document queryselectorall d foreach function d var t d textcontent tolowercase d style display v t indexof v none if v t indexof v d open true n h escape cnj or base h escape processo cnj or base len ordem len paginas avis join cards nopen os path join saida processo organizado html w encoding utf write pag nprint npeças achadas em ordem nfor x in ordem print s 24s s fd x data x tipo x pg nif sem texto print atenção d página s sem texto foto escaneada len sem texto nprint ntirei d linha s de rodapé assinatura lista em o que saiu txt o texto do processo não foi cortado len saiu nprint pasta saida nprint processo organizado html abrir e ler com busca nprint para ia md levar para a ia resumir gastando pouco nprint texto limpo txt o processo inteiro limpo em ordem n n resumo com ia grátis nimport urllib request urllib error narq chave os path join os path expanduser sk chave ia ndef pedir chave n k os environ get sk chave ia strip n if not k and os path exists arq chave n k open arq chave encoding utf read strip n if k return k n print npara o resumo preciso de uma chave de ia grátis fica só neste computador em arq chave n print gemini aistudio google com groq console groq com openrouter openrouter ai ou escreva ollama n try n import tkinter as tk n from tkinter import simpledialog n r tk tk r withdraw r attributes topmost true n k simpledialog askstring chave da ia cole a chave gemini groq openrouter ou escreva ollama nfica só neste computador show or n r destroy n except exception n try k input cole a chave aqui e aperte enter ou só enter para pular strip n except exception k n if k n with open arq chave w encoding utf as f f write k n try os chmod arq chave 0o600 n except exception pass n return k ndef http url dados none cab none n req urllib request request url data json dumps dados encode if dados is not none else none headers dict content type application json cab or n with urllib request urlopen req timeout as r return json loads r read decode utf ndef escolher modelo lista prefs n for p in prefs n for m in lista n if p in m return m n return lista if lista else none ndef perguntar ia chave sistema texto n base os environ get sk ia base n if chave startswith aiza and not base n ms http https generativelanguage googleapis com v1beta models key chave get models n nomes m name replace models for m in ms if generatecontent in m get supportedgenerationmethods n mod os environ get sk modelo or escolher modelo n for n in nomes if flash in n and lite not in n or nomes flash n print gemini modelo mod n j http https generativelanguage googleapis com v1beta models mod generatecontent key chave n systeminstruction parts text sistema contents role user parts text texto n return join p get text for p in j candidates content parts n if not base n base https api groq com openai if chave startswith gsk else https openrouter ai api if chave startswith sk or else http localhost if chave lower ollama else https api openai com n cab if chave lower ollama else authorization bearer chave n mod os environ get sk modelo n if not mod n try nomes m id for m in http base models cab cab get data n except exception nomes n mod escolher modelo nomes free 70b versatile llama qwen gpt if openrouter in base else escolher modelo nomes 70b versatile llama qwen gpt n print base split modelo mod n j http base chat completions model mod messages role system content sistema role user content texto cab n return j choices message content nsistema você é assistente de um advogado brasileiro responda em português simples use só o material do processo enviado n não invente fatos datas números de processo nem jurisprudência cite a página entre colchetes ex p n se algo não estiver no material diga não consta no material npedido faça um resumo deste processo com estas partes n n em que pé está situação atual em ou frases n2 linha do tempo data o que aconteceu página n n última decisão e o que ela manda fazer n4 prazos e próximo passo possível deixe claro que o advogado deve conferir o prazo no sistema n n pontos de atenção o que pode dar problema n nmaterial n n nmaterial open os path join saida para ia md encoding utf read nlimpo open os path join saida texto limpo txt encoding utf read nif len material len limpo resumo body font 16px system ui max width 780px margin auto padding 14px 16px white space pre wrap h escape resumo do processo cnj or base n feito por ia a partir do pdf confira as páginas e os prazos no sistema n n resumo n print n n resumo n n print n resumo salvo em resumo ia md e resumo ia html n except urllib error httperror as e n corpo e read decode utf replace n print n a ia recusou str e code corpo n if e code in print a chave pode estar errada para trocar apague o arquivo arq chave e rode de novo n except exception as e n print n não consegui falar com a ia e n a organização ficou pronta o para ia md pode ser colado em qualquer ia nabrir pasta saida nprint pronto n desc escolha o pdf do processo organiza peças datas ordem cronológica limpeza e pede o resumo para uma ia grátis gemini groq openrouter ou ollama em que pé está linha do tempo com páginas última decisão prazos e pontos de atenção a chave é pedida vez e fica só no computador quando 11t20 00z id pr organizar processo nome organizar processo limpar ordem cronológica tipo py code arquivo organizar processo py n organizar processo limpar ordem cronológica escolha o pdf do processo ou vários pdfs docx txt separa cada peça descobre o tipo petição laudo decisão sentença e a data põe em ordem cronológica tira rodapés assinaturas links sem cortar o texto e copia o trecho decisivo de cada peça gera página com busca para ia md para a ia resumir gastando pouco n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport re json zipfile datetime html as h npypdf garantir pypdf narqs escolher escolha o processo um ou vários pdfs txt docx processo pdf txt docx todos varios true nif not arqs n cands sorted os path join down a for a in os listdir down if a lower endswith pdf key os path getmtime n if not cands print não achei pdf em down print pronto sys exit n arqs cands print usei o pdf mais novo arqs n ler páginas npaginas arq n texto nfor a in arqs n nome os path basename a n try n if a lower endswith pdf n r pypdf pdfreader a n for i p in enumerate r pages n paginas append arq nome n i texto p extract text or n print lido nome len r pages pág n elif a lower endswith docx n x zipfile zipfile a read word document xml decode utf replace n x re sub r n x x re sub r x n paginas append arq nome n texto h unescape x print lido nome n else n paginas append arq nome n texto open a encoding utf errors replace read print lido nome n except exception as e n print não consegui ler nome str e nif not paginas print nada para ler print pronto sys exit nsem texto p for p in paginas if len p texto strip and n max len paginas nsaiu ndef limpar t n fora n linhas n for l in t splitlines n s l strip n if any r match s for r in lixo or s in repet fora append s continue n linhas append l rstrip n t n join linhas n t re sub r w n w r t palavra quebrada no fim da linha n t re sub r else n lista append i i tipo tipo data dt quem quem pg pg texto limpo trecho trecho tipo limpo strip nordem sorted lista key lambda x x data or datetime datetime x i n salvar nbase os path splitext os path basename arqs nsaida os path join down base organizado os makedirs saida exist ok true nfd lambda d d strftime d m y if d else sem data nwith open os path join saida texto limpo txt w encoding utf as f n for x in ordem f write n n s s s n s fd x data x tipo x pg x texto nwith open os path join saida o que saiu txt w encoding utf as f n f write linhas tiradas rodapés assinaturas links cabeçalhos repetidos n n n join sorted set saiu nmd processo cnj or base índice cronológico n gerado sem ia os trechos abaixo são copiados do processo não são resumo para a ia resuma usando só este material e cite a página entre colchetes n data peça onde s s s fd x data x tipo x pg for x in ordem nfor x in ordem n if x trecho md s s s fd x data x tipo x pg x trecho nopen os path join saida para ia md w encoding utf write n join md ncards nfor x in ordem n cards append s s s s s s n fd x data h escape x tipo h escape x pg h escape x quem if x quem else n trecho decisivo copiado do processo s h escape x trecho replace n if x trecho else n h escape x texto navis d página s sem texto escaneadas foto precisam de ocr s len sem texto join s p d p arq p n for p in sem texto if sem texto else npag s n html height overflow hidden overscroll behavior auto body position fixed inset overflow y auto overflow x hidden overscroll behavior contain body font 15px system ui max width 820px margin auto padding 12px 16px 40px background f6f7f9 color 1d2330 n media prefers color scheme dark body background 0f141b color e6edf3 d background 18202b important tr background 1f2a1f important n d background fff border 1px solid ccd border radius 10px margin 8px padding 8px 10px summary cursor pointer small opacity n pre white space pre wrap overflow wrap anywhere font 13px system ui max height 60vh overflow auto tr background eef8ee border radius 8px padding 8px margin 8px white space normal n av color a16207 input width padding 9px border radius 8px border 1px solid ccd font size 15px n s d peça s em ordem cronológica d página s s n s n q oninput function var v q value tolowercase document queryselectorall d foreach function d var t d textcontent tolowercase d style display v t indexof v none if v t indexof v d open true n h escape cnj or base h escape processo cnj or base len ordem len paginas avis join cards nopen os path join saida processo organizado html w encoding utf write pag nprint npeças achadas em ordem nfor x in ordem print s 24s s fd x data x tipo x pg nif sem texto print atenção d página s sem texto foto escaneada len sem texto nprint ntirei d linha s de rodapé assinatura lista em o que saiu txt o texto do processo não foi cortado len saiu nprint pasta saida nprint processo organizado html abrir e ler com busca nprint para ia md levar para a ia resumir gastando pouco nprint texto limpo txt o processo inteiro limpo em ordem nabrir pasta saida nprint pronto n desc escolha o pdf do processo ou vários pdfs docx txt separa cada peça descobre o tipo petição laudo decisão sentença e a data põe em ordem cronológica tira rodapés assinaturas links sem cortar o texto e copia o trecho decisivo de cada peça gera página com busca para ia md para a ia resumir gastando pouco quando 10t22 00z onde ambos aceita pdf docx txt id pr verificar pc nome verificar o computador tipo py code arquivo verificar pc py n verificar o computador mostra se tem python node npm e git e o espaço livre não muda nada n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport platform nprint verificando o aparelho nprint sistema platform system platform release nprint pasta de downloads down nfor nome cmd in python python node node npm npm git git n cam shutil which cmd or shutil which py if cmd python else none n if not cam n print falta nome continue n try n v subprocess run cam version capture output true text true timeout shell false stdout strip or n except exception as e n v achei mas não respondeu str e n print ok nome ljust v splitlines if v else ntry n t u l shutil disk usage casa n print espaço livre 1f gb de 1f gb l 1e9 t 1e9 nexcept exception pass nprint no que falta dá para instalar de graça nprint node para converter projetos da replit https nodejs org nprint git https git scm com nprint pronto n desc mostra se tem python node npm e git e o espaço livre não muda nada quando 10t22 00z onde pc aceita id pr raio x projeto nome raio x do projeto rotas pontes plano tipo py code arquivo raio x projeto py n raio x do projeto rotas pontes plano escolha o zip da replit mostra as telas o que o app chama no servidor o que está quebrado as pontes para ia modelos antigos e se o plano manual da replit confere com o código gera raio x md para levar à ia n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport re zipfile glob ntexto ts tsx js jsx mjs cjs py md json html htm txt vue npular re compile r node modules dist build git cache next coverage attached assets ndef pegar projeto titulo n escolhe o zip ou a pasta do projeto devolve nome caminho texto pasta ou none n z escolher titulo escolha o zip cancelar escolher pasta zip zip n pasta none n if not z n pasta escolher ou escolha a pasta do projeto pasta true n if not z and not pasta n zs sorted glob glob os path join down zip key os path getmtime n if not zs print não achei zip em down print pronto sys exit n z zs print usei o zip mais novo z n arqs n if z n nome os path splitext os path basename z n with zipfile zipfile z as zz n ns n for n in zz namelist if not n endswith n raiz ns split if ns and all in n and n split ns split for n in ns else n for n in ns n c n len raiz n if c and c lower endswith texto and not pular search c n try arqs c zz read n decode utf replace n except exception pass n else n nome os path basename pasta rstrip n for r ds fs in os walk pasta n for f in fs n c os path relpath os path join r f pasta replace n if c lower endswith texto and not pular search c n try arqs c open os path join r f encoding utf errors replace read n except exception pass n print projeto nome len arqs arquivo s de código texto n return nome arqs z or pasta ndef linha de texto pos return texto count n pos n nimport json html as h nnome a origem pegar projeto raio x do projeto nehserv lambda c bool re search r server api backend functions c or c startswith server index and not c endswith tsx jsx md ncod c t for c t in a items if not c endswith md txt json html htm n telas rotas do app ntelas nfor c t in cod items n if ehserv c continue n for m in re finditer r bpath s s s s t n if not m group startswith api telas append m group c linha de t m start n chamadas do app ao servidor nre ch r fetch s r apirequest s get post put patch delete s s n r apirequest s r axios get post put patch delete s r querykey s s api nchamadas nfor c t in cod items n if ehserv c continue n for r in re ch n for m in re finditer r t chamadas append m group c linha de t m start n rotas do servidor e pontes o servidor chama outro site nservidor pontes nfor c t in cod items n defs m start m group upper m group for m in re finditer r b app router server api r get post put patch delete all s t n defs m start rota m group for m in re finditer r w route s t n for p met rota in defs servidor append met rota c linha de t p n for m in re finditer r https a za z0 d s t n url m group n if re search r localhost example com w3 org schema org github com issues blob url continue n if not re search r fetch axios request https get post url endpoint base t max m start m start re i continue n antes d for d in defs if d s h escape l if l startswith else s h escape l if l startswith else s h escape l for l in md if l nopen os path join saida raio x html w encoding utf write raio x s body font 15px system ui max width 760px margin auto padding 14px 16px overflow wrap anywhere h2 font size 17px margin top 20px border bottom 1px solid ccc s h escape nome corpo nprint nresumo nprint telas d chamadas d rotas no servidor d len set telas len chamadas len servidor nprint chamadas sem rota d pontes d modelos antigos d imports quebrados d len quebradas len pontes sum for m in modelos if m len quebrados nif planos print plano confere d de d itens sum for p in planos if p len planos nprint relatório em saida raio x html para ler raio x md para levar à ia nabrir pasta saida nprint pronto n desc escolha o zip da replit mostra as telas o que o app chama no servidor o que está quebrado as pontes para ia modelos antigos e se o plano manual da replit confere com o código gera raio x md para levar à ia quando 10t22 00z onde ambos aceita zip id pr pasta replit nome raio x da pasta da replit o que presta e o que é lixo tipo py code arquivo pasta replit py n raio x da pasta da replit o que presta e o que é lixo escolha a pasta ou o zip gigante que você baixou da replit mostra quanto é lixo node modules pythonlibs cache acha apks e scripts python que fazem apk as skills e a memória da ia replit md e junta numa linha do tempo todos os textos que você colou para a replit guarda só o essencial num zip pequeno não apaga nada n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport zipfile re datetime html as h nlixo re compile r node modules pythonlibs cache upm pycache npm venv venv site packages git dist build next gradle expo coverage nz escolher escolha o zip baixado da replit cancelar escolher a pasta zip zip npasta none if z else escolher escolha a pasta baixada da replit pasta true nif not z and not pasta n import glob n zs sorted glob glob os path join down zip key os path getmtime n if not zs print não achei zip em down print pronto sys exit n z zs print usei o zip mais novo z nitens caminho tamanho nif z n zz zipfile zipfile z nome os path splitext os path basename z n for i in zz infolist n if not i is dir itens append i filename i file size n ler lambda c zz read c nelse n nome os path basename pasta rstrip n for r ds fs in os walk pasta n rel os path relpath r pasta replace n if lixo search rel não entra nas pastas de lixo só soma o tamanho n tot n for r2 f2 in os walk r n for f in f2 n try tot os path getsize os path join r2 f n except oserror pass n itens append rel pasta inteira tot ds continue n for f in fs n c os path join r f n try itens append os path relpath c pasta replace os path getsize c n except oserror pass n ler lambda c open os path join pasta c rb read nprint arquivos len itens tamanho total 1f mb sum t for t in itens 1e6 ncat n lixo pode apagar o app baixa de novo lambda c lixo search c n apk exe achados lambda c c lower endswith apk aab exe msi n seus pedidos para a replit textos colados lambda c attached assets in c and c lower endswith txt md n imagens e arquivos que você mandou lambda c attached assets in c n skills instruções da ia lambda c skills in c lower or skill in c lower split n estado do agente da replit lambda c c startswith local agents replit agent or local state in c n manuais memória da ia md lambda c c lower endswith md or c split lower in replit md claude md gemini md agents md n scripts python lambda c c lower endswith py n voz tts lambda c re search r tts voz voice speech c re i n configuração do projeto lambda c c split in replit replit nix package json pyproject toml requirements txt vite config ts tsconfig json capacitor config json buildozer spec n código do app lambda c re search r tsx jsx mjs cjs html css json kt java xml gradle c re i n outros lambda c true ngrupos n for n in cat nfor c t in itens n for n f in cat n if f c grupos n append c t break n scripts que fazem apk nfazapk nfor c t in grupos scripts python n try n s ler c decode utf replace n if re search r apksigner zipalign aapt keystore buildozer androidmanifest apk b jarsigner p4a python for android s re i fazapk append c n except exception pass n linha do tempo dos pedidos o nome tem a hora pasted npedidos nfor c t in grupos seus pedidos para a replit textos colados n m re search r d c n quando datetime datetime fromtimestamp int m group if m else none n try txt ler c decode utf replace n except exception txt n pedidos append quando c txt npedidos sort key lambda x x or datetime datetime x n salvar nsaida os path join down nome raio x replit os makedirs saida exist ok true nmb lambda l sum t for t in l 1e6 nwith open os path join saida pedidos replit md w encoding utf as f n f write o que você pediu para a replit em ordem n n n for q c txt in pedidos f write s s n n s n n q strftime d m y h m if q else sem data c split txt strip nlevar apk exe achados seus pedidos para a replit textos colados skills instruções da ia estado do agente da replit n manuais memória da ia md scripts python voz tts configuração do projeto código do app imagens e arquivos que você mandou ness os path join saida nome essencial zip n pulados nwith zipfile zipfile ess w zipfile zip deflated as out n for g in levar n for c t in grupos g n if c endswith pasta inteira continue n if t 25e6 and not c lower endswith apk exe pulados continue n try out writestr c ler c n n except exception pulados nlinhas nfor g in cat n l grupos g n if not l continue n linhas append s d arquivo s 1f mb h escape g len l mb l n mostrar sorted l key lambda x x if g startswith else l n linhas append join s 0f kb s h escape c t faz apk if c in fazapk else for c t in mostrar if len l len mostrar else npag raio x da pasta n html height overflow hidden overscroll behavior auto body position fixed inset overflow y auto overflow x hidden overscroll behavior contain body font 15px system ui max width 860px margin auto padding 12px 16px 40px overflow wrap anywhere h2 font size 16px margin top 20px small opacity font weight normal li font size 13px n raio x da pasta s 1f mb no total 1f mb é lixo pacotes que o app baixa de novo n s tem só o que importa d arquivos pedidos replit md tem os d textos que você colou para a replit em ordem de data s n h escape nome sum t for t in itens 1e6 mb grupos cat h escape os path basename ess n len pedidos join linhas nopen os path join saida raio x pasta html w encoding utf write pag nprint no que tem na pasta nfor g in cat n if grupos g print 48s 5d arq 1f mb g len grupos g mb grupos g nif fazapk print n scripts que fazem apk fazapk sep n nif grupos apk exe achados print n apk exe dentro da pasta s 0f kb c t for c t in grupos apk exe achados sep n nprint nguardei só o essencial em ess d arquivos s n d grandes demais ficaram de fora pulados if pulados else nprint nada foi apagado a pasta original está intacta nabrir pasta saida nprint pronto n desc escolha a pasta ou o zip gigante que você baixou da replit mostra quanto é lixo node modules pythonlibs cache acha apks e scripts python que fazem apk as skills e a memória da ia replit md e junta numa linha do tempo todos os textos que você colou para a replit guarda só o essencial num zip pequeno não apaga nada quando 10t22 00z onde ambos aceita zip id pr trocar gemini nome trocar o gemini antigo tipo py code arquivo trocar gemini py n trocar o gemini antigo faz uma cópia do projeto trocando modelos velhos gemini pro pelo novo avisa se usa o sdk antigo o original fica intacto n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport re zipfile glob ntexto ts tsx js jsx mjs cjs py md json html htm txt vue npular re compile r node modules dist build git cache next coverage attached assets ndef pegar projeto titulo n escolhe o zip ou a pasta do projeto devolve nome caminho texto pasta ou none n z escolher titulo escolha o zip cancelar escolher pasta zip zip n pasta none n if not z n pasta escolher ou escolha a pasta do projeto pasta true n if not z and not pasta n zs sorted glob glob os path join down zip key os path getmtime n if not zs print não achei zip em down print pronto sys exit n z zs print usei o zip mais novo z n arqs n if z n nome os path splitext os path basename z n with zipfile zipfile z as zz n ns n for n in zz namelist if not n endswith n raiz ns split if ns and all in n and n split ns split for n in ns else n for n in ns n c n len raiz n if c and c lower endswith texto and not pular search c n try arqs c zz read n decode utf replace n except exception pass n else n nome os path basename pasta rstrip n for r ds fs in os walk pasta n for f in fs n c os path relpath os path join r f pasta replace n if c lower endswith texto and not pular search c n try arqs c open os path join r f encoding utf errors replace read n except exception pass n print projeto nome len arqs arquivo s de código texto n return nome arqs z or pasta ndef linha de texto pos return texto count n pos n nnovo gemini flash cmd return subprocess run cmd cwd raiz shell true returncode nif roda npm install no audit no fund print no npm install deu erro veja acima print pronto sys exit n o build da replit às vezes dá erro só na parte do servidor a pasta das telas sai mesmo assim nif build in scripts roda npm run build nelse roda npx yes vite build ncands d for d in os path join raiz dist public os path join raiz dist os path join raiz client dist os path join raiz build if os path exists os path join d index html nif not cands print nnão saiu a pasta com index html o erro está acima print pronto sys exit ndestino os path join down nome html nif os path exists destino shutil rmtree destino nshutil copytree cands destino nprint npronto versão html em destino nprint lembrete o que vinha do servidor da replit banco login api não vem junto nabrir pasta destino nprint pronto n desc escolha o zip da replit ele instala monta e entrega a pasta em html precisa do node quando 10t22 00z onde pc aceita id pr organizar downloads nome organizar a pasta downloads tipo py code arquivo organizar downloads py n organizar a pasta downloads separa os arquivos em pastas pdfs imagens documentos não apaga nada e dá para desfazer n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport json ngrupos n pdfs pdf imagens jpg jpeg png gif webp heic bmp svg n documentos doc docx odt rtf txt md planilhas xls xlsx ods csv n compactados zip rar 7z tar gz programas exe msi apk bat n audio e video mp3 ogg opus m4a wav mp4 mkv webm mov n paginas e codigo html htm js css json py ts tsx n npula crdownload part tmp download npasta escolher qual pasta organizar cancelar downloads pasta true or down nprint organizando pasta nlog n nfor nome in sorted os listdir pasta n cam os path join pasta nome n if not os path isfile cam or nome startswith organizador or nome lower endswith pula continue n ext os path splitext nome lower n grupo next g for g e in grupos items if ext and ext in e split outros n dest dir os path join pasta grupo os makedirs dest dir exist ok true n dest os path join dest dir nome i n while os path exists dest n b e os path splitext nome dest os path join dest dir s d s b i e i n shutil move cam dest log append cam dest n n print grupo os path basename dest nwith open os path join pasta organizador log json w encoding utf as f n json dump log f ensure ascii false indent nprint n d arquivo s guardados em pastas nada foi apagado n nprint para voltar como estava receita desfazer organização nabrir pasta pasta nprint pronto n desc separa os arquivos em pastas pdfs imagens documentos não apaga nada e dá para desfazer quando 10t22 00z onde pc aceita id pr desfazer organizar nome desfazer organização tipo py code arquivo desfazer organizar py n desfazer organização volta os arquivos para onde estavam antes do organizar n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport json npasta escolher qual pasta voltar como era cancelar downloads pasta true or down narq os path join pasta organizador log json nif not os path exists arq n print não achei o registro da organização nesta pasta pasta print pronto sys exit nlog json load open arq encoding utf n nfor orig dest in reversed log n if os path exists dest and not os path exists orig n shutil move dest orig n nfor g in set os path dirname d for d in log n try os rmdir g n except oserror pass nos rename arq arq usado nprint d arquivo s voltaram para o lugar n nprint pronto n desc volta os arquivos para onde estavam antes do organizar quando 10t22 00z onde pc aceita id pr achar repetidos nome achar arquivos repetidos tipo py code arquivo achar repetidos py n achar arquivos repetidos lista os arquivos iguais e quanto espaço dá para liberar não apaga nada n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport hashlib npasta escolher em qual pasta procurar repetidos cancelar downloads pasta true or down nprint procurando repetidos em pasta não apago nada npor tam nfor raiz dirs arqs in os walk pasta n dirs d for d in dirs if not d startswith n for a in arqs n c os path join raiz a n try por tam setdefault os path getsize c append c n except oserror pass ngrupos nfor tam lista in por tam items n if len lista ngrupos sort key lambda x x len x ntotal sum t len g for t g in grupos nlinhas repetidos em s dá para liberar 1f mb pasta total 1e6 nfor t g in grupos n linhas append 2f mb x d t 1e6 len g n linhas c for c in g linhas append nrel os path join pasta repetidos txt nopen rel w encoding utf write n join linhas nprint n join linhas nprint d grupo s de repetidos lista completa em s len grupos rel nprint pronto n desc lista os arquivos iguais e quanto espaço dá para liberar não apaga nada quando 10t22 00z onde ambos aceita id pr juntar pdfs nome juntar pdfs tipo py code arquivo juntar pdfs py n juntar pdfs escolha vários pdfs e eles viram um só na ordem do nome n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport datetime npypdf garantir pypdf narqs escolher escolha os pdfs para juntar na ordem do nome pdf pdf varios true nif not arqs n pj os path join down juntar n os makedirs pj exist ok true n arqs os path join pj a for a in os listdir pj if a lower endswith pdf n if not arqs n print ponha os pdfs na pasta pj e rode de novo print pronto sys exit narqs sorted arqs key lambda c os path basename c lower nw pypdf pdfwriter pags nfor c in arqs n try n r pypdf pdfreader c n for p in r pages w add page p pags n print os path basename c d pág len r pages n except exception as e n print pulei os path basename c str e nsaida os path join os path dirname arqs juntado datetime datetime now strftime y m d h m pdf nwith open saida wb as f w write f nprint njuntei d arquivo s d página s s len arqs pags saida nabrir pasta os path dirname saida nprint pronto n desc escolha vários pdfs e eles viram um só na ordem do nome quando 10t22 00z onde ambos aceita pdf id pr pdf para texto nome pdf para texto tipo py code arquivo pdf para texto py n pdf para texto tira o texto do pdf e salva um txt do lado com o número de cada página n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n npypdf garantir pypdf narq escolher escolha o pdf pdf pdf nif not arq n pdfs sorted os path join down a for a in os listdir down if a lower endswith pdf key os path getmtime n if not pdfs print não achei pdf em down print pronto sys exit n arq pdfs print usei o pdf mais novo arq nr pypdf pdfreader arq partes vazias nfor i p in enumerate r pages n t p extract text or strip n if not t vazias n partes append p d n s i t nsaida os path splitext arq txt nopen saida w encoding utf write n n join partes nprint d página s s len r pages saida nif vazias print atenção d página s sem texto são foto escaneadas precisam de ocr vazias nprint pronto n desc tira o texto do pdf e salva um txt do lado com o número de cada página quando 10t22 00z onde ambos aceita pdf window sk receita rodar arquivo receitas rodar py chamado pelo mini sk python receitas rodar py nome projeto arquivo caminho nimport os sys json runpy naqui os getcwd nos environ sk down os path join aqui saida os makedirs os environ sk down exist ok true nnome modo sys argv sys argv if len sys argv else nif modo projeto os environ sk escolhidos json dumps os path join aqui nelif modo arquivo os environ sk escolhidos json dumps os path abspath x for x in sys argv nsys argv nome py os path abspath x for x in sys argv if modo arquivo else nome py nprint receita nome entrada modo or ela pergunta resultado vai para a pasta saida do projeto ntry n runpy run path os path join aqui receitas nome py run name main nexcept systemexit n pass nprint n pronto no mini sk toque em trazer o resultado pasta saida n arrumar ferramentas versão pronta function var r id pr arrumar ferramentas nome arrumar ferramentas versão pronta tipo py onde ambos aceita zip desc projeto com muitas ferramentas html ou o que o montar criou tira as igualzinhas fica só a versão mais nova de cada tsx a b c a c dá o nome de dentro ao download e cria a pasta versao pronta limpa index com cartões ferramentas nada é apagado do projeto code arquivo arrumar ferramentas py n arrumar ferramentas versão pronta escolha o zip do projeto com muitas ferramentas html ou o que o montar criou tira as igualzinhas fica só a versão mais nova de cada tsx a b c a c dá o nome de dentro ao download e cria a pasta versao pronta limpa index com cartões ferramentas nada é apagado n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport re zipfile glob ntexto ts tsx js jsx mjs cjs py md json html htm txt vue npular re compile r node modules dist build git cache next coverage attached assets ndef pegar projeto titulo n escolhe o zip ou a pasta do projeto devolve nome caminho texto pasta ou none n z escolher titulo escolha o zip cancelar escolher pasta zip zip n pasta none n if not z n pasta escolher ou escolha a pasta do projeto pasta true n if not z and not pasta n zs sorted glob glob os path join down zip key os path getmtime n if not zs print não achei zip em down print pronto sys exit n z zs print usei o zip mais novo z n arqs n if z n nome os path splitext os path basename z n with zipfile zipfile z as zz n ns n for n in zz namelist if not n endswith n raiz ns split if ns and all in n and n split ns split for n in ns else n for n in ns n c n len raiz n if c and c lower endswith texto and not pular search c n try arqs c zz read n decode utf replace n except exception pass n else n nome os path basename pasta rstrip n for r ds fs in os walk pasta n for f in fs n c os path relpath os path join r f pasta replace n if c lower endswith texto and not pular search c n try arqs c open os path join r f encoding utf errors replace read n except exception pass n print projeto nome len arqs arquivo s de código texto n return nome arqs z or pasta ndef linha de texto pos return texto count n pos n nimport json hashlib html as h nnome a origem pegar projeto arrumar ferramentas versão pronta nmolde n n titulo

**client/public/ferramentas/mini-sk/js/lib/receitas-prontas.js** — 131.9 KB, 13 linhas, 5 funções
- O que faz: "%s '\n ' html{height:100%;overflow:hidden;overscroll-behavior:auto}body{position:fixed;inset:0;overflow-y:auto;overflow-x:hidden;overscroll-behavior:contain}body{font:15px/1.5 system-ui;max-width:820px;margin:0 auto;padding:12px 16px 40px;background:#f6f7f9;color:#1d2330}'\n '@media(prefers-color-scheme:dark){body{background:#0f141b;color:#e6edf3}.d{background:#18202b!important}.tr{background:#1f2a1f!important}}'\n '.d{background:#fff;border:1px solid #ccd;border-radius:10px;margin:8px 0;padding:8px 10px}summary{cursor:pointer}small{opacity:.7}'\n 'pre{white-space:pre-wrap;overflow-wrap:anywhere;font:13px/1.5 system-ui;max-height:60vh;overflow:auto}.tr{background:#eef8ee;border-radius:8px;padding:8px;margin:8px 0;white-space:normal}'\n '.av{color:#a16207}input{width:100%%;padding:9px;border-radius:8px;border:1px solid #ccd;font-size:15px} '\n ' 📂 %s %d peça(s) em ordem cronológica · %d página(s) %s'\n ' %s'\n ' q.oninput=function(){var v=q.value.toLowerCase();document.querySelectorAll(\".d\").forEach(function(d){var t=d.textContent.toLowerCase();d.style.display=!v||t.indexOf(v)>=0?\"\":\"none\";if(v&&t.indexOf(v)>=0)d.open=true})} ') % (\n H.escape(CNJ or base), H.escape(\"Processo \" + (CNJ or base)), len(ordem), len(paginas), avis, \"\".join(cards))\nopen(os.path.join(saida, \"PROCESSO-ORGANIZADO.html\"), \"w\", encoding=\"utf-8\").write(pag)\nprint(\"\\nPeças achadas (em ordem):\")\nfor x in ordem: print(\" %s %-24s %s\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"]))\nif sem_texto: print(\"Atenção: %d página(s) sem texto (foto/escaneada).\" % len(sem_texto))\nprint(\"\\nTirei %d linha(s) de rodapé/assinatura (lista em O-QUE-SAIU.txt). O texto do processo não foi cortado.\" % len(saiu))\nprint(\"Pasta:\", saida)\nprint(\" PROCESSO-ORGANIZADO.html -> abrir e ler (com busca)\")\nprint(\" PARA-IA.md -> levar para a IA resumir gastando pouco\")\nprint(\" TEXTO-LIMPO.txt -> o processo inteiro limpo, em ordem\")\n\n# ---------- 6. resumo com IA (grátis) ----------\nimport urllib.request, urllib.error\nARQ_CHAVE = os.path.join(os.path.expanduser(\"~\"), \".sk_chave_ia\")\ndef pedir_chave():\n k = os.environ.get(\"SK_CHAVE_IA\", \"\").strip()\n if not k and os.path.exists(ARQ_CHAVE):\n k = open(ARQ_CHAVE, encoding=\"utf-8\").read().strip()\n if k: return k\n print(\"\\nPara o RESUMO, preciso de uma chave de IA GRÁTIS (fica só neste computador, em\", ARQ_CHAVE + \").\")\n print(\" Gemini: aistudio.google.com · Groq: console.groq.com · OpenRouter: openrouter.ai · ou escreva ollama\")\n try:\n import tkinter as tk\n from tkinter import simpledialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n k = simpledialog.askstring(\"Chave da IA\", \"Cole a chave (Gemini, Groq, OpenRouter) ou escreva ollama.\\nFica só neste computador.\", show=\"*\") or \"\"\n r.destroy()\n except Exception:\n try: k = input(\"Cole a chave aqui e aperte Enter (ou só Enter para pular): \").strip()\n except Exception: k = \"\"\n if k:\n with open(ARQ_CHAVE, \"w\", encoding=\"utf-8\") as f: f.write(k)\n try: os.chmod(ARQ_CHAVE, 0o600)\n except Exception: pass\n return k\ndef http(url, dados=None, cab=None):\n req = urllib.request.Request(url, data=json.dumps(dados).encode() if dados is not None else None, headers=dict({\"Content-Type\": \"application/json\"}, **(cab or {})))\n with urllib.request.urlopen(req, timeout=180) as r: return json.loads(r.read().decode(\"utf-8\"))\ndef escolher_modelo(lista, prefs):\n for p in prefs:\n for m in lista:\n if p in m: return m\n return lista[0] if lista else None\ndef perguntar_ia(chave, sistema, texto):\n base = os.environ.get(\"SK_IA_BASE\")\n if chave.startswith(\"AIza\") and not base:\n ms = http(\"https://generativelanguage.googleapis.com/v1beta/models?key=\" + chave).get(\"models\", [])\n nomes = [m[\"name\"].replace(\"models/\", \"\") for m in ms if \"generateContent\" in m.get(\"supportedGenerationMethods\", [])]\n mod = os.environ.get(\"SK_MODELO\") or escolher_modelo([n for n in nomes if \"flash\" in n and \"lite\" not in n] or nomes, [\"flash\"])\n print(\"🤖 Gemini, modelo\", mod)\n j = http(\"https://generativelanguage.googleapis.com/v1beta/models/\" + mod + \":generateContent?key=\" + chave,\n {\"systemInstruction\": {\"parts\": [{\"text\": sistema}]}, \"contents\": [{\"role\": \"user\", \"parts\": [{\"text\": texto}]}]})\n return \"\".join(p.get(\"text\", \"\") for p in j[\"candidates\"][0][\"content\"][\"parts\"])\n if not base:\n base = \"https://api.groq.com/openai/v1\" if chave.startswith(\"gsk_\") else \"https://openrouter.ai/api/v1\" if chave.startswith(\"sk-or-\") else \"http://localhost:11434/v1\" if chave.lower() == \"ollama\" else \"https://api.openai.com/v1\"\n cab = {} if chave.lower() == \"ollama\" else {\"Authorization\": \"Bearer \" + chave}\n mod = os.environ.get(\"SK_MODELO\")\n if not mod:\n try: nomes = [m[\"id\"] for m in http(base + \"/models\", cab=cab).get(\"data\", [])]\n except Exception: nomes = []\n mod = escolher_modelo(nomes, [\":free\", \"70b\", \"versatile\", \"llama\", \"qwen\", \"gpt\"]) if \"openrouter\" in base else escolher_modelo(nomes, [\"70b\", \"versatile\", \"llama\", \"qwen\", \"gpt\"])\n print(\"🤖\", base.split(\"/\")[2], \"modelo\", mod)\n j = http(base + \"/chat/completions\", {\"model\": mod, \"messages\": [{\"role\": \"system\", \"content\": sistema}, {\"role\": \"user\", \"content\": texto}]}, cab)\n return j[\"choices\"][0][\"message\"][\"content\"]\nSISTEMA = (\"Você é assistente de um advogado brasileiro. Responda em português simples. Use SÓ o material do processo enviado — \"\n \"não invente fatos, datas, números de processo nem jurisprudência. Cite a página entre colchetes, ex.: [p.12]. \"\n \"Se algo não estiver no material, diga 'não consta no material'.\")\nPEDIDO = (\"Faça um RESUMO deste processo com estas partes:\\n\"\n \"1) EM QUE PÉ ESTÁ (situação atual, em 2 ou 3 frases)\\n2) LINHA DO TEMPO (data — o que aconteceu [página])\\n\"\n \"3) ÚLTIMA DECISÃO e o que ela manda fazer\\n4) PRAZOS E PRÓXIMO PASSO POSSÍVEL (deixe claro que o advogado deve conferir o prazo no sistema)\\n\"\n \"5) PONTOS DE ATENÇÃO (o que pode dar problema)\\n\\nMATERIAL:\\n\\n\")\nmaterial = open(os.path.join(saida, \"PARA-IA.md\"), encoding=\"utf-8\").read()\nlimpo = open(os.path.join(saida, \"TEXTO-LIMPO.txt\"), encoding=\"utf-8\").read()\nif len(material) + len(limpo) Resumo body{font:16px/1.6 system-ui;max-width:780px;margin:0 auto;padding:14px 16px;white-space:pre-wrap} ' + H.escape(\"Resumo do processo \" + (CNJ or base) + \"\\n(Feito por IA a partir do PDF — confira as páginas e os prazos no sistema.)\\n\\n\" + resumo))\n print(\"\\n\" + \"=\" * 60 + \"\\n\" + resumo + \"\\n\" + \"=\" * 60)\n print(\"\\n✅ Resumo salvo em RESUMO-IA.md e RESUMO-IA.html\")\n except urllib.error.HTTPError as e:\n corpo = e.read().decode(\"utf-8\", \"replace\")[:300]\n print(\"\\n❌ A IA recusou (\" + str(e.code) + \"):\", corpo)\n if e.code in (400, 401, 403): print(\" A chave pode estar errada. Para trocar, apague o arquivo\", ARQ_CHAVE, \"e rode de novo.\")\n except Exception as e:\n print(\"\\n❌ Não consegui falar com a IA:\", e, \"\\n A organização ficou pronta; o PARA-IA.md pode ser colado em qualquer IA.\")\nabrir_pasta(saida)\nprint(\"PRONTO\")\n", "desc": "Escolha o PDF do processo: organiza (peças, datas, ordem cronológica, limpeza) e pede o RESUMO para uma IA grátis (Gemini, Groq, OpenRouter ou Ollama): em que pé está, linha do tempo com páginas, última decisão, prazos e pontos de atenção. A chave é pedida 1 vez e fica só no computador.", "quando": "2026-12-11T20:00:00Z"}, {"id": "pr-organizar_processo", "nome": "⚖️ Organizar processo (limpar + ordem cronológica)", "tipo": "py", "code": "# arquivo: organizar_processo.py\n# ⚖️ Organizar processo (limpar + ordem cronológica) — Escolha o PDF do processo (ou vários PDFs/.docx/.txt): separa cada peça, descobre o tipo (petição, laudo, decisão, sentença…) e a data, põe em ORDEM CRONOLÓGICA, tira rodapés/assinaturas/links sem cortar o texto, e copia o trecho decisivo de cada peça. Gera página com busca + PARA-IA.md (para a IA resumir gastando pouco).\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport re, json, zipfile, datetime, html as H\npypdf = garantir(\"pypdf\")\narqs = escolher(\"Escolha o processo (um ou vários PDFs, .txt, .docx)\", [(\"Processo\", \"*.pdf *.txt *.docx\"), (\"Todos\", \"*.*\")], varios=True)\nif not arqs:\n cands = sorted([os.path.join(DOWN, a) for a in os.listdir(DOWN) if a.lower().endswith(\".pdf\")], key=os.path.getmtime)\n if not cands: print(\"Não achei PDF em\", DOWN); print(\"PRONTO\"); sys.exit()\n arqs = [cands[-1]]; print(\"Usei o PDF mais novo:\", arqs[0])\n# ---------- 1. ler páginas ----------\npaginas = [] # {arq, n, texto}\nfor a in arqs:\n nome = os.path.basename(a)\n try:\n if a.lower().endswith(\".pdf\"):\n r = pypdf.PdfReader(a)\n for i, p in enumerate(r.pages, 1):\n paginas.append({\"arq\": nome, \"n\": i, \"texto\": p.extract_text() or \"\"})\n print(\" lido:\", nome, \"-\", len(r.pages), \"pág.\")\n elif a.lower().endswith(\".docx\"):\n x = zipfile.ZipFile(a).read(\"word/document.xml\").decode(\"utf-8\", \"replace\")\n x = re.sub(r\" \", \"\\n\", x); x = re.sub(r\" ]+>\", \"\", x)\n paginas.append({\"arq\": nome, \"n\": 1, \"texto\": H.unescape(x)}); print(\" lido:\", nome)\n else:\n paginas.append({\"arq\": nome, \"n\": 1, \"texto\": open(a, encoding=\"utf-8\", errors=\"replace\").read()}); print(\" lido:\", nome)\n except Exception as e:\n print(\" ! não consegui ler\", nome, \"-\", str(e)[:80])\nif not paginas: print(\"Nada para ler.\"); print(\"PRONTO\"); sys.exit()\nsem_texto = [p for p in paginas if len(p[\"texto\"].strip()) = 5 and n >= max(3, len(paginas) * 0.4)}\nsaiu = []\ndef limpar(t):\n fora = []\n linhas = []\n for l in t.splitlines():\n s = l.strip()\n if any(r.match(s) for r in LIXO) or s in repet: fora.append(s); continue\n linhas.append(l.rstrip())\n t = \"\\n\".join(linhas)\n t = re.sub(r\"(\\w)-\\n(\\w)\", r\"\\1\\2\", t) # palavra quebrada no fim da linha\n t = re.sub(r\"(? 1 else \"\")\n lista.append({\"i\": i, \"tipo\": tipo, \"data\": dt, \"quem\": quem, \"pg\": pg, \"texto\": limpo, \"trecho\": trecho(tipo, limpo).strip()})\nordem = sorted(lista, key=lambda x: (x[\"data\"] or datetime.datetime(9999, 1, 1), x[\"i\"]))\n# ---------- 5. salvar ----------\nbase = os.path.splitext(os.path.basename(arqs[0]))[0]\nsaida = os.path.join(DOWN, base + \"-organizado\"); os.makedirs(saida, exist_ok=True)\nfd = lambda d: d.strftime(\"%d/%m/%Y\") if d else \"sem data\"\nwith open(os.path.join(saida, \"TEXTO-LIMPO.txt\"), \"w\", encoding=\"utf-8\") as f:\n for x in ordem: f.write(\"\\n\\n==== %s — %s — %s ====\\n%s\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"], x[\"texto\"]))\nwith open(os.path.join(saida, \"O-QUE-SAIU.txt\"), \"w\", encoding=\"utf-8\") as f:\n f.write(\"Linhas tiradas (rodapés, assinaturas, links, cabeçalhos repetidos):\\n\\n\" + \"\\n\".join(sorted(set(saiu))))\nmd = [\"# Processo \" + (CNJ or base) + \" — índice cronológico\", \"\",\n \"Gerado sem IA. Os trechos abaixo são COPIADOS do processo (não são resumo). Para a IA: resuma usando só este material e cite a página entre colchetes.\", \"\",\n \"| Data | Peça | Onde |\", \"|---|---|---|\"] + [\"| %s | %s | %s |\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"]) for x in ordem] + [\"\"]\nfor x in ordem:\n if x[\"trecho\"]: md += [\"## %s — %s [%s]\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"]), x[\"trecho\"], \"\"]\nopen(os.path.join(saida, \"PARA-IA.md\"), \"w\", encoding=\"utf-8\").write(\"\\n\".join(md))\ncards = []\nfor x in ordem:\n cards.append(' %s · %s %s%s %s %s ' % (\n fd(x[\"data\"]), H.escape(x[\"tipo\"]), H.escape(x[\"pg\"]), (\" · \" + H.escape(x[\"quem\"][:50])) if x[\"quem\"] else \"\",\n (' Trecho decisivo (copiado do processo): %s ' % H.escape(x[\"trecho\"]).replace(\"\\n\", \" \")) if x[\"trecho\"] else \"\",\n H.escape(x[\"texto\"])))\navis = (' ⚠️ %d página(s) sem texto (escaneadas/foto) — precisam de OCR: %s ' % (len(sem_texto), \", \".join(\"%s p.%d\" % (p[\"arq\"], p[\"n\"]) for p in sem_texto[:30]))) if sem_texto else \"\"\npag = (' %s '\n ' html{height:100%;overflow:hidden;overscroll-behavior:auto}body{position:fixed;inset:0;overflow-y:auto;overflow-x:hidden;overscroll-behavior:contain}body{font:15px/1.5 system-ui;max-width:820px;margin:0 auto;padding:12px 16px 40px;background:#f6f7f9;color:#1d2330}'\n '@media(prefers-color-scheme:dark){body{background:#0f141b;color:#e6edf3}.d{background:#18202b!important}.tr{background:#1f2a1f!important}}'\n '.d{background:#fff;border:1px solid #ccd;border-radius:10px;margin:8px 0;padding:8px 10px}summary{cursor:pointer}small{opacity:.7}'\n 'pre{white-space:pre-wrap;overflow-wrap:anywhere;font:13px/1.5 system-ui;max-height:60vh;overflow:auto}.tr{background:#eef8ee;border-radius:8px;padding:8px;margin:8px 0;white-space:normal}'\n '.av{color:#a16207}input{width:100%%;padding:9px;border-radius:8px;border:1px solid #ccd;font-size:15px} '\n ' 📂 %s %d peça(s) em ordem cronológica · %d página(s) %s'\n ' %s'\n ' q.oninput=function(){var v=q.value.toLowerCase();document.querySelectorAll(\".d\").forEach(function(d){var t=d.textContent.toLowerCase();d.style.display=!v||t.indexOf(v)>=0?\"\":\"none\";if(v&&t.indexOf(v)>=0)d.open=true})} ') % (\n H.escape(CNJ or base), H.escape(\"Processo \" + (CNJ or base)), len(ordem), len(paginas), avis, \"\".join(cards))\nopen(os.path.join(saida, \"PROCESSO-ORGANIZADO.html\"), \"w\", encoding=\"utf-8\").write(pag)\nprint(\"\\nPeças achadas (em ordem):\")\nfor x in ordem: print(\" %s %-24s %s\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"]))\nif sem_texto: print(\"Atenção: %d página(s) sem texto (foto/escaneada).\" % len(sem_texto))\nprint(\"\\nTirei %d linha(s) de rodapé/assinatura (lista em O-QUE-SAIU.txt). O texto do processo não foi cortado.\" % len(saiu))\nprint(\"Pasta:\", saida)\nprint(\" PROCESSO-ORGANIZADO.html -> abrir e ler (com busca)\")\nprint(\" PARA-IA.md -> levar para a IA resumir gastando pouco\")\nprint(\" TEXTO-LIMPO.txt -> o processo inteiro limpo, em ordem\")\nabrir_pasta(saida)\nprint(\"PRONTO\")\n", "desc": "Escolha o PDF do processo (ou vários PDFs/.docx/.txt): separa cada peça, descobre o tipo (petição, laudo, decisão, sentença…) e a data, põe em ORDEM CRONOLÓGICA, tira rodapés/assinaturas/links sem cortar o texto, e copia o trecho decisivo de cada peça. Gera página com busca + PARA-IA.md (para a IA resumir gastando pouco).", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ".pdf,.docx,.txt"}, {"id": "pr-verificar_pc", "nome": "🩺 Verificar o computador", "tipo": "py", "code": "# arquivo: verificar_pc.py\n# 🩺 Verificar o computador — Mostra se tem Python, Node, npm e Git, e o espaço livre. Não muda nada.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport platform\nprint(\"== Verificando o aparelho ==\")\nprint(\"Sistema:\", platform.system(), platform.release())\nprint(\"Pasta de downloads:\", DOWN)\nfor nome, cmd in [(\"Python\", \"python\"), (\"Node\", \"node\"), (\"npm\", \"npm\"), (\"Git\", \"git\")]:\n cam = shutil.which(cmd) or (shutil.which(\"py\") if cmd == \"python\" else None)\n if not cam:\n print(\" FALTA \", nome); continue\n try:\n v = subprocess.run([cam, \"--version\"], capture_output=True, text=True, timeout=20, shell=False).stdout.strip() or \"?\"\n except Exception as e:\n v = \"achei, mas não respondeu (\" + str(e)[:60] + \")\"\n print(\" OK \", nome.ljust(7), v.splitlines()[0] if v else \"\")\ntry:\n t, u, l = shutil.disk_usage(CASA)\n print(\"Espaço livre: %.1f GB de %.1f GB\" % (l / 1e9, t / 1e9))\nexcept Exception: pass\nprint(\"\\nO que FALTA dá para instalar de graça:\")\nprint(\" Node (para converter projetos da Replit): https://nodejs.org\")\nprint(\" Git: https://git-scm.com\")\nprint(\"PRONTO\")\n", "desc": "Mostra se tem Python, Node, npm e Git, e o espaço livre. Não muda nada.", "quando": "2026-12-10T22:50:00Z", "onde": "pc", "aceita": ""}, {"id": "pr-raio_x_projeto", "nome": "🔎 Raio-X do projeto (rotas, pontes, plano)", "tipo": "py", "code": "# arquivo: raio_x_projeto.py\n# 🔎 Raio-X do projeto (rotas, pontes, plano) — Escolha o .zip da Replit: mostra as telas, o que o app chama no servidor, o que está quebrado, as \"pontes\" para IA, modelos antigos e se o PLANO/manual da Replit confere com o código. Gera RAIO-X.md para levar à IA.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport re, zipfile, glob\nTEXTO = (\".ts\", \".tsx\", \".js\", \".jsx\", \".mjs\", \".cjs\", \".py\", \".md\", \".json\", \".html\", \".htm\", \".txt\", \".vue\")\nPULAR = re.compile(r\"(^|/)(node_modules|dist|build|\\.git|\\.cache|\\.next|coverage|attached_assets)(/|$)\")\ndef pegar_projeto(titulo):\n \"\"\"Escolhe o .zip (ou a pasta) do projeto. Devolve (nome, {caminho: texto}, pasta_ou_None).\"\"\"\n z = escolher(titulo + \" — escolha o .zip (Cancelar = escolher pasta)\", [(\"ZIP\", \"*.zip\")])\n pasta = None\n if not z:\n pasta = escolher(\"Ou escolha a PASTA do projeto\", pasta=True)\n if not z and not pasta:\n zs = sorted(glob.glob(os.path.join(DOWN, \"*.zip\")), key=os.path.getmtime)\n if not zs: print(\"Não achei .zip em\", DOWN); print(\"PRONTO\"); sys.exit()\n z = zs[-1]; print(\"Usei o .zip mais novo:\", z)\n arqs = {}\n if z:\n nome = os.path.splitext(os.path.basename(z))[0]\n with zipfile.ZipFile(z) as zz:\n ns = [n for n in zz.namelist() if not n.endswith(\"/\")]\n raiz = ns[0].split(\"/\")[0] + \"/\" if ns and all(\"/\" in n and n.split(\"/\")[0] == ns[0].split(\"/\")[0] for n in ns) else \"\"\n for n in ns:\n c = n[len(raiz):]\n if c and c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = zz.read(n).decode(\"utf-8\", \"replace\")\n except Exception: pass\n else:\n nome = os.path.basename(pasta.rstrip(\"/\\\\\"))\n for r, ds, fs in os.walk(pasta):\n for f in fs:\n c = os.path.relpath(os.path.join(r, f), pasta).replace(\"\\\\\", \"/\")\n if c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = open(os.path.join(r, f), encoding=\"utf-8\", errors=\"replace\").read()\n except Exception: pass\n print(\"Projeto:\", nome, \"-\", len(arqs), \"arquivo(s) de código/texto\")\n return nome, arqs, (z or pasta)\ndef linha_de(texto, pos): return texto.count(\"\\n\", 0, pos) + 1\n\nimport json, html as H\nnome, A, origem = pegar_projeto(\"Raio-X do projeto\")\nehServ = lambda c: bool(re.search(r\"(^|/)(server|api|backend|functions)/\", c)) or c.startswith((\"server.\", \"index.\")) and not c.endswith((\".tsx\", \".jsx\", \".md\"))\ncod = {c: t for c, t in A.items() if not c.endswith((\".md\", \".txt\", \".json\", \".html\", \".htm\"))}\n# 1) telas (rotas do app)\ntelas = []\nfor c, t in cod.items():\n if ehServ(c): continue\n for m in re.finditer(r\"\"\"\\bpath\\s*[:=]\\s*\\{?\\s*[\"'`](/[^\"'`\\s]*)[\"'`]\"\"\", t):\n if not m.group(1).startswith(\"/api\"): telas.append((m.group(1), c, linha_de(t, m.start())))\n# 2) chamadas do app ao servidor\nRE_CH = [r\"\"\"fetch\\(\\s*[`'\"](/[^`'\"?]*)\"\"\", r\"\"\"apiRequest\\(\\s*[\"'`](?:GET|POST|PUT|PATCH|DELETE)[\"'`]\\s*,\\s*[`'\"](/[^`'\"?]*)\"\"\",\n r\"\"\"apiRequest\\(\\s*[`'\"](/[^`'\"?]*)\"\"\", r\"\"\"axios\\.(?:get|post|put|patch|delete)\\(\\s*[`'\"](/[^`'\"?]*)\"\"\", r\"\"\"queryKey:\\s*\\[\\s*[`'\"](/api[^`'\"?]*)\"\"\"]\nchamadas = []\nfor c, t in cod.items():\n if ehServ(c): continue\n for r in RE_CH:\n for m in re.finditer(r, t): chamadas.append((m.group(1), c, linha_de(t, m.start())))\n# 3) rotas do servidor e \"pontes\" (o servidor chama outro site)\nservidor, pontes = [], []\nfor c, t in cod.items():\n defs = [(m.start(), m.group(1).upper(), m.group(2)) for m in re.finditer(r\"\"\"\\b(?:app|router|server|api|r)\\.(get|post|put|patch|delete|all)\\(\\s*[\"'`](/[^\"'`]*)\"\"\", t)]\n defs += [(m.start(), \"ROTA\", m.group(1)) for m in re.finditer(r\"\"\"@\\w+\\.route\\(\\s*[\"'](/[^\"']*)\"\"\", t)]\n for p, met, rota in defs: servidor.append((met, rota, c, linha_de(t, p)))\n for m in re.finditer(r\"\"\"https?://[A-Za-z0-9.\\-]+(?::\\d+)?(?:/[^\\s\"'`)<>]*)?\"\"\", t):\n url = m.group(0)\n if re.search(r\"(localhost|127\\.0\\.0\\.1|example\\.com|w3\\.org|schema\\.org|github\\.com/.+/(issues|blob))\", url): continue\n if not re.search(r\"(fetch|axios|request|https?\\.get|post|url|endpoint|base)\", t[max(0, m.start() - 160):m.start()], re.I): continue\n antes = [d for d in defs if d[0] %s \" % H.escape(l[3:]) if l.startswith(\"## \") else \" %s \" % H.escape(l[2:]) if l.startswith(\"# \") else \" %s \" % H.escape(l) for l in md if l)\nopen(os.path.join(saida, \"RAIO-X.html\"), \"w\", encoding=\"utf-8\").write(' Raio-X %s body{font:15px/1.5 system-ui;max-width:760px;margin:0 auto;padding:14px 16px;overflow-wrap:anywhere}h2{font-size:17px;margin-top:20px;border-bottom:1px solid #ccc} %s' % (H.escape(nome), corpo))\nprint(\"\\nResumo:\")\nprint(\" telas: %d | chamadas: %d | rotas no servidor: %d\" % (len(set(telas)), len(chamadas), len(servidor)))\nprint(\" ❌ chamadas sem rota: %d | 🌉 pontes: %d | ⚠️ modelos antigos: %d | ❌ imports quebrados: %d\" % (len(quebradas), len(pontes), sum(1 for m in modelos if m[1]), len(quebrados)))\nif planos: print(\" plano confere: %d de %d itens\" % (sum(1 for p in planos if p[3]), len(planos)))\nprint(\"Relatório em:\", saida, \"(RAIO-X.html para ler, RAIO-X.md para levar à IA)\")\nabrir_pasta(saida)\nprint(\"PRONTO\")\n", "desc": "Escolha o .zip da Replit: mostra as telas, o que o app chama no servidor, o que está quebrado, as \"pontes\" para IA, modelos antigos e se o PLANO/manual da Replit confere com o código. Gera RAIO-X.md para levar à IA.", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ".zip"}, {"id": "pr-pasta_replit", "nome": "🗂 Raio-X da pasta da Replit (o que presta e o que é lixo)", "tipo": "py", "code": "# arquivo: pasta_replit.py\n# 🗂 Raio-X da pasta da Replit (o que presta e o que é lixo) — Escolha a pasta ou o .zip gigante que você baixou da Replit: mostra quanto é lixo (node_modules, .pythonlibs, .cache…), acha APKs e scripts Python que fazem APK, as skills e a memória da IA (replit.md), e junta numa linha do tempo TODOS os textos que você colou para a Replit. Guarda só o essencial num .zip pequeno. Não apaga nada.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport zipfile, re, datetime, html as H\nLIXO = re.compile(r\"(^|/)(node_modules|\\.pythonlibs|\\.cache|\\.upm|__pycache__|\\.npm|\\.venv|venv|site-packages|\\.git|dist|build|\\.next|\\.gradle|\\.expo|coverage)(/|$)\")\nz = escolher(\"Escolha o .zip baixado da Replit (Cancelar = escolher a pasta)\", [(\"ZIP\", \"*.zip\")])\npasta = None if z else escolher(\"Escolha a PASTA baixada da Replit\", pasta=True)\nif not z and not pasta:\n import glob\n zs = sorted(glob.glob(os.path.join(DOWN, \"*.zip\")), key=os.path.getmtime)\n if not zs: print(\"Não achei .zip em\", DOWN); print(\"PRONTO\"); sys.exit()\n z = zs[-1]; print(\"Usei o .zip mais novo:\", z)\nitens = [] # (caminho, tamanho)\nif z:\n zz = zipfile.ZipFile(z); nome = os.path.splitext(os.path.basename(z))[0]\n for i in zz.infolist():\n if not i.is_dir(): itens.append((i.filename, i.file_size))\n ler = lambda c: zz.read(c)\nelse:\n nome = os.path.basename(pasta.rstrip(\"/\\\\\"))\n for r, ds, fs in os.walk(pasta):\n rel = os.path.relpath(r, pasta).replace(\"\\\\\", \"/\")\n if LIXO.search(rel + \"/\"): # não entra nas pastas de lixo, só soma o tamanho\n tot = 0\n for r2, _, f2 in os.walk(r):\n for f in f2:\n try: tot += os.path.getsize(os.path.join(r2, f))\n except OSError: pass\n itens.append((rel + \"/(pasta inteira)\", tot)); ds[:] = []; continue\n for f in fs:\n c = os.path.join(r, f)\n try: itens.append((os.path.relpath(c, pasta).replace(\"\\\\\", \"/\"), os.path.getsize(c)))\n except OSError: pass\n ler = lambda c: open(os.path.join(pasta, c), \"rb\").read()\nprint(\"Arquivos:\", len(itens), \"| tamanho total: %.1f MB\" % (sum(t for _, t in itens) / 1e6))\nCAT = [\n (\"🗑 Lixo (pode apagar — o app baixa de novo)\", lambda c: LIXO.search(c)),\n (\"📦 APK / EXE achados\", lambda c: c.lower().endswith((\".apk\", \".aab\", \".exe\", \".msi\"))),\n (\"💬 Seus pedidos para a Replit (textos colados)\", lambda c: \"attached_assets/\" in c and c.lower().endswith((\".txt\", \".md\"))),\n (\"🖼 Imagens e arquivos que você mandou\", lambda c: \"attached_assets/\" in c),\n (\"🧠 Skills (instruções da IA)\", lambda c: \"/skills/\" in \"/\" + c.lower() or \"skill\" in c.lower().split(\"/\")[-1]),\n (\"🤖 Estado do agente da Replit\", lambda c: c.startswith((\".local/\", \".agents/\", \".replit-agent\")) or \"/.local/state/\" in c),\n (\"📘 Manuais / memória da IA (.md)\", lambda c: c.lower().endswith(\".md\") or c.split(\"/\")[-1].lower() in (\"replit.md\", \"claude.md\", \"gemini.md\", \"agents.md\")),\n (\"🐍 Scripts Python\", lambda c: c.lower().endswith(\".py\")),\n (\"🗣 Voz / TTS\", lambda c: re.search(r\"tts|voz|voice|speech\", c, re.I)),\n (\"⚙️ Configuração do projeto\", lambda c: c.split(\"/\")[-1] in (\".replit\", \"replit.nix\", \"package.json\", \"pyproject.toml\", \"requirements.txt\", \"vite.config.ts\", \"tsconfig.json\", \"capacitor.config.json\", \"buildozer.spec\")),\n (\"💻 Código do app\", lambda c: re.search(r\"\\.(tsx?|jsx?|mjs|cjs|html?|css|json|kt|java|xml|gradle)$\", c, re.I)),\n (\"❔ Outros\", lambda c: True)]\ngrupos = {n: [] for n, _ in CAT}\nfor c, t in itens:\n for n, f in CAT:\n if f(c): grupos[n].append((c, t)); break\n# scripts que fazem APK\nfazApk = []\nfor c, t in grupos[\"🐍 Scripts Python\"]:\n try:\n s = ler(c).decode(\"utf-8\", \"replace\")\n if re.search(r\"apksigner|zipalign|aapt|keystore|buildozer|AndroidManifest|\\.apk\\b|jarsigner|p4a|python-for-android\", s, re.I): fazApk.append(c)\n except Exception: pass\n# linha do tempo dos pedidos (o nome tem a hora: Pasted-...-1733750000000_...)\npedidos = []\nfor c, t in grupos[\"💬 Seus pedidos para a Replit (textos colados)\"]:\n m = re.search(r\"(1[6-9]\\d{11})\", c)\n quando = datetime.datetime.fromtimestamp(int(m.group(1)) / 1000) if m else None\n try: txt = ler(c).decode(\"utf-8\", \"replace\")\n except Exception: txt = \"\"\n pedidos.append((quando, c, txt))\npedidos.sort(key=lambda x: (x[0] or datetime.datetime(1970, 1, 1), x[1]))\n# ---------- salvar ----------\nsaida = os.path.join(DOWN, nome + \"-raio-x-replit\"); os.makedirs(saida, exist_ok=True)\nmb = lambda l: sum(t for _, t in l) / 1e6\nwith open(os.path.join(saida, \"PEDIDOS-REPLIT.md\"), \"w\", encoding=\"utf-8\") as f:\n f.write(\"# O que você pediu para a Replit (em ordem)\\n\\n\")\n for q, c, txt in pedidos: f.write(\"## %s — %s\\n\\n%s\\n\\n\" % (q.strftime(\"%d/%m/%Y %H:%M\") if q else \"sem data\", c.split(\"/\")[-1], txt.strip()[:20000]))\nLEVAR = [\"📦 APK / EXE achados\", \"💬 Seus pedidos para a Replit (textos colados)\", \"🧠 Skills (instruções da IA)\", \"🤖 Estado do agente da Replit\",\n \"📘 Manuais / memória da IA (.md)\", \"🐍 Scripts Python\", \"🗣 Voz / TTS\", \"⚙️ Configuração do projeto\", \"💻 Código do app\", \"🖼 Imagens e arquivos que você mandou\"]\ness = os.path.join(saida, nome + \"-essencial.zip\"); n = 0; pulados = 0\nwith zipfile.ZipFile(ess, \"w\", zipfile.ZIP_DEFLATED) as out:\n for g in LEVAR:\n for c, t in grupos[g]:\n if c.endswith(\"(pasta inteira)\"): continue\n if t > 25e6 and not c.lower().endswith((\".apk\", \".exe\")): pulados += 1; continue\n try: out.writestr(c, ler(c)); n += 1\n except Exception: pulados += 1\nlinhas = []\nfor g, _ in CAT:\n l = grupos[g]\n if not l: continue\n linhas.append(\" %s %d arquivo(s) · %.1f MB \" % (H.escape(g), len(l), mb(l)))\n mostrar = sorted(l, key=lambda x: -x[1])[:60] if g.startswith(\"🗑\") else l[:200]\n linhas.append(\" \" + \"\".join(\" %s %.0f KB %s \" % (H.escape(c), t / 1024, \" 🔧 faz APK \" if c in fazApk else \"\") for c, t in mostrar) + (\" … \" if len(l) > len(mostrar) else \"\") + \" \")\npag = (' Raio-X da pasta '\n ' html{height:100%;overflow:hidden;overscroll-behavior:auto}body{position:fixed;inset:0;overflow-y:auto;overflow-x:hidden;overscroll-behavior:contain}body{font:15px/1.5 system-ui;max-width:860px;margin:0 auto;padding:12px 16px 40px;overflow-wrap:anywhere}h2{font-size:16px;margin-top:20px}small{opacity:.65;font-weight:normal}li{font-size:13px} '\n ' 🗂 Raio-X da pasta: %s %.1f MB no total · %.1f MB é lixo (pacotes que o app baixa de novo). '\n ' 📦 %s tem só o que importa (%d arquivos). 💬 PEDIDOS-REPLIT.md tem os %d textos que você colou para a Replit, em ordem de data. %s') % (\n H.escape(nome), sum(t for _, t in itens) / 1e6, mb(grupos[CAT[0][0]]), H.escape(os.path.basename(ess)), n, len(pedidos), \"\".join(linhas))\nopen(os.path.join(saida, \"RAIO-X-PASTA.html\"), \"w\", encoding=\"utf-8\").write(pag)\nprint(\"\\nO que tem na pasta:\")\nfor g, _ in CAT:\n if grupos[g]: print(\" %-48s %5d arq. %8.1f MB\" % (g, len(grupos[g]), mb(grupos[g])))\nif fazApk: print(\"\\n🔧 Scripts que fazem APK:\", *fazApk, sep=\"\\n \")\nif grupos[\"📦 APK / EXE achados\"]: print(\"\\n📦 APK/EXE dentro da pasta:\", *(\"%s (%.0f KB)\" % (c, t / 1024) for c, t in grupos[\"📦 APK / EXE achados\"]), sep=\"\\n \")\nprint(\"\\nGuardei só o essencial em:\", ess, \"(%d arquivos%s)\" % (n, \", %d grandes demais ficaram de fora\" % pulados if pulados else \"\"))\nprint(\"Nada foi apagado. A pasta original está intacta.\")\nabrir_pasta(saida)\nprint(\"PRONTO\")\n", "desc": "Escolha a pasta ou o .zip gigante que você baixou da Replit: mostra quanto é lixo (node_modules, .pythonlibs, .cache…), acha APKs e scripts Python que fazem APK, as skills e a memória da IA (replit.md), e junta numa linha do tempo TODOS os textos que você colou para a Replit. Guarda só o essencial num .zip pequeno. Não apaga nada.", "quando": "2026-12-10T22:40:00Z", "onde": "ambos", "aceita": ".zip"}, {"id": "pr-trocar_gemini", "nome": "🔁 Trocar o Gemini antigo", "tipo": "py", "code": "# arquivo: trocar_gemini.py\n# 🔁 Trocar o Gemini antigo — Faz uma CÓPIA do projeto trocando modelos velhos (gemini-pro, 1.5, 2.0…) pelo novo. Avisa se usa o SDK antigo. O original fica intacto.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport re, zipfile, glob\nTEXTO = (\".ts\", \".tsx\", \".js\", \".jsx\", \".mjs\", \".cjs\", \".py\", \".md\", \".json\", \".html\", \".htm\", \".txt\", \".vue\")\nPULAR = re.compile(r\"(^|/)(node_modules|dist|build|\\.git|\\.cache|\\.next|coverage|attached_assets)(/|$)\")\ndef pegar_projeto(titulo):\n \"\"\"Escolhe o .zip (ou a pasta) do projeto. Devolve (nome, {caminho: texto}, pasta_ou_None).\"\"\"\n z = escolher(titulo + \" — escolha o .zip (Cancelar = escolher pasta)\", [(\"ZIP\", \"*.zip\")])\n pasta = None\n if not z:\n pasta = escolher(\"Ou escolha a PASTA do projeto\", pasta=True)\n if not z and not pasta:\n zs = sorted(glob.glob(os.path.join(DOWN, \"*.zip\")), key=os.path.getmtime)\n if not zs: print(\"Não achei .zip em\", DOWN); print(\"PRONTO\"); sys.exit()\n z = zs[-1]; print(\"Usei o .zip mais novo:\", z)\n arqs = {}\n if z:\n nome = os.path.splitext(os.path.basename(z))[0]\n with zipfile.ZipFile(z) as zz:\n ns = [n for n in zz.namelist() if not n.endswith(\"/\")]\n raiz = ns[0].split(\"/\")[0] + \"/\" if ns and all(\"/\" in n and n.split(\"/\")[0] == ns[0].split(\"/\")[0] for n in ns) else \"\"\n for n in ns:\n c = n[len(raiz):]\n if c and c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = zz.read(n).decode(\"utf-8\", \"replace\")\n except Exception: pass\n else:\n nome = os.path.basename(pasta.rstrip(\"/\\\\\"))\n for r, ds, fs in os.walk(pasta):\n for f in fs:\n c = os.path.relpath(os.path.join(r, f), pasta).replace(\"\\\\\", \"/\")\n if c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = open(os.path.join(r, f), encoding=\"utf-8\", errors=\"replace\").read()\n except Exception: pass\n print(\"Projeto:\", nome, \"-\", len(arqs), \"arquivo(s) de código/texto\")\n return nome, arqs, (z or pasta)\ndef linha_de(texto, pos): return texto.count(\"\\n\", 0, pos) + 1\n\nNOVO = \"gemini-3.8-flash\" # >\", cmd); return subprocess.run(cmd, cwd=raiz, shell=True).returncode\nif roda(\"npm install --no-audit --no-fund\") != 0: print(\"\\nO npm install deu erro (veja acima).\"); print(\"PRONTO\"); sys.exit()\n# o build da Replit às vezes dá erro só na parte do servidor; a pasta das telas sai mesmo assim\nif \"build\" in scripts: roda(\"npm run build\")\nelse: roda(\"npx --yes vite build\")\ncands = [d for d in [os.path.join(raiz, \"dist\", \"public\"), os.path.join(raiz, \"dist\"), os.path.join(raiz, \"client\", \"dist\"), os.path.join(raiz, \"build\")] if os.path.exists(os.path.join(d, \"index.html\"))]\nif not cands: print(\"\\nNão saiu a pasta com index.html. O erro está acima.\"); print(\"PRONTO\"); sys.exit()\ndestino = os.path.join(DOWN, nome + \"-html\")\nif os.path.exists(destino): shutil.rmtree(destino)\nshutil.copytree(cands[0], destino)\nprint(\"\\nPronto! Versão HTML em:\", destino)\nprint(\"Lembrete: o que vinha do servidor da Replit (banco, login, /api) não vem junto.\")\nabrir_pasta(destino)\nprint(\"PRONTO\")\n", "desc": "Escolha o .zip da Replit: ele instala, monta e entrega a pasta em HTML. Precisa do Node.", "quando": "2026-12-10T22:50:00Z", "onde": "pc", "aceita": ""}, {"id": "pr-organizar_downloads", "nome": "🗂 Organizar a pasta Downloads", "tipo": "py", "code": "# arquivo: organizar_downloads.py\n# 🗂 Organizar a pasta Downloads — Separa os arquivos em pastas (PDFs, Imagens, Documentos…). Não apaga nada e dá para desfazer.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport json\nGRUPOS = {\n \"PDFs\": \".pdf\", \"Imagens\": \".jpg .jpeg .png .gif .webp .heic .bmp .svg\",\n \"Documentos\": \".doc .docx .odt .rtf .txt .md\", \"Planilhas\": \".xls .xlsx .ods .csv\",\n \"Compactados\": \".zip .rar .7z .tar .gz\", \"Programas\": \".exe .msi .apk .bat\",\n \"Audio e Video\": \".mp3 .ogg .opus .m4a .wav .mp4 .mkv .webm .mov\",\n \"Paginas e Codigo\": \".html .htm .js .css .json .py .ts .tsx\",\n}\nPULA = (\".crdownload\", \".part\", \".tmp\", \".download\")\npasta = escolher(\"Qual pasta organizar? (Cancelar = Downloads)\", pasta=True) or DOWN\nprint(\"Organizando:\", pasta)\nlog, n = [], 0\nfor nome in sorted(os.listdir(pasta)):\n cam = os.path.join(pasta, nome)\n if not os.path.isfile(cam) or nome.startswith(\"_organizador\") or nome.lower().endswith(PULA): continue\n ext = os.path.splitext(nome)[1].lower()\n grupo = next((g for g, e in GRUPOS.items() if ext and ext in e.split()), \"Outros\")\n dest_dir = os.path.join(pasta, grupo); os.makedirs(dest_dir, exist_ok=True)\n dest = os.path.join(dest_dir, nome); i = 2\n while os.path.exists(dest):\n b, e = os.path.splitext(nome); dest = os.path.join(dest_dir, \"%s (%d)%s\" % (b, i, e)); i += 1\n shutil.move(cam, dest); log.append([cam, dest]); n += 1\n print(\" ->\", grupo + \"/\", os.path.basename(dest))\nwith open(os.path.join(pasta, \"_organizador_log.json\"), \"w\", encoding=\"utf-8\") as f:\n json.dump(log, f, ensure_ascii=False, indent=1)\nprint(\"\\n%d arquivo(s) guardados em pastas. Nada foi apagado.\" % n)\nprint(\"Para voltar como estava: receita 'Desfazer organização'.\")\nabrir_pasta(pasta)\nprint(\"PRONTO\")\n", "desc": "Separa os arquivos em pastas (PDFs, Imagens, Documentos…). Não apaga nada e dá para desfazer.", "quando": "2026-12-10T22:50:00Z", "onde": "pc", "aceita": ""}, {"id": "pr-desfazer_organizar", "nome": "↩️ Desfazer organização", "tipo": "py", "code": "# arquivo: desfazer_organizar.py\n# ↩️ Desfazer organização — Volta os arquivos para onde estavam antes do \"Organizar\".\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport json\npasta = escolher(\"Qual pasta voltar como era? (Cancelar = Downloads)\", pasta=True) or DOWN\narq = os.path.join(pasta, \"_organizador_log.json\")\nif not os.path.exists(arq):\n print(\"Não achei o registro da organização nesta pasta:\", pasta); print(\"PRONTO\"); sys.exit()\nlog = json.load(open(arq, encoding=\"utf-8\")); n = 0\nfor orig, dest in reversed(log):\n if os.path.exists(dest) and not os.path.exists(orig):\n shutil.move(dest, orig); n += 1\nfor g in set(os.path.dirname(d) for _, d in log):\n try: os.rmdir(g)\n except OSError: pass\nos.rename(arq, arq + \".usado\")\nprint(\"%d arquivo(s) voltaram para o lugar.\" % n)\nprint(\"PRONTO\")\n", "desc": "Volta os arquivos para onde estavam antes do \"Organizar\".", "quando": "2026-12-10T22:50:00Z", "onde": "pc", "aceita": ""}, {"id": "pr-achar_repetidos", "nome": "👯 Achar arquivos repetidos", "tipo": "py", "code": "# arquivo: achar_repetidos.py\n# 👯 Achar arquivos repetidos — Lista os arquivos iguais e quanto espaço dá para liberar. Não apaga nada.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport hashlib\npasta = escolher(\"Em qual pasta procurar repetidos? (Cancelar = Downloads)\", pasta=True) or DOWN\nprint(\"Procurando repetidos em:\", pasta, \"(não apago nada)\")\npor_tam = {}\nfor raiz, dirs, arqs in os.walk(pasta):\n dirs[:] = [d for d in dirs if not d.startswith(\".\")]\n for a in arqs:\n c = os.path.join(raiz, a)\n try: por_tam.setdefault(os.path.getsize(c), []).append(c)\n except OSError: pass\ngrupos = []\nfor tam, lista in por_tam.items():\n if len(lista) 1]\ngrupos.sort(key=lambda x: -x[0] * (len(x[1]) - 1))\ntotal = sum(t * (len(g) - 1) for t, g in grupos)\nlinhas = [\"REPETIDOS em %s — dá para liberar %.1f MB\" % (pasta, total / 1e6), \"\"]\nfor t, g in grupos:\n linhas.append(\"%.2f MB x%d:\" % (t / 1e6, len(g)))\n linhas += [\" \" + c for c in g]; linhas.append(\"\")\nrel = os.path.join(pasta, \"_repetidos.txt\")\nopen(rel, \"w\", encoding=\"utf-8\").write(\"\\n\".join(linhas))\nprint(\"\\n\".join(linhas[:40]))\nprint(\"%d grupo(s) de repetidos. Lista completa em: %s\" % (len(grupos), rel))\nprint(\"PRONTO\")\n", "desc": "Lista os arquivos iguais e quanto espaço dá para liberar. Não apaga nada.", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ""}, {"id": "pr-juntar_pdfs", "nome": "📎 Juntar PDFs", "tipo": "py", "code": "# arquivo: juntar_pdfs.py\n# 📎 Juntar PDFs — Escolha vários PDFs e eles viram um só (na ordem do nome).\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport datetime\npypdf = garantir(\"pypdf\")\narqs = escolher(\"Escolha os PDFs para juntar (na ordem do nome)\", [(\"PDF\", \"*.pdf\")], varios=True)\nif not arqs:\n pj = os.path.join(DOWN, \"Juntar\")\n os.makedirs(pj, exist_ok=True)\n arqs = [os.path.join(pj, a) for a in os.listdir(pj) if a.lower().endswith(\".pdf\")]\n if not arqs:\n print(\"Ponha os PDFs na pasta\", pj, \"e rode de novo.\"); print(\"PRONTO\"); sys.exit()\narqs = sorted(arqs, key=lambda c: os.path.basename(c).lower())\nw = pypdf.PdfWriter(); pags = 0\nfor c in arqs:\n try:\n r = pypdf.PdfReader(c)\n for p in r.pages: w.add_page(p); pags += 1\n print(\" +\", os.path.basename(c), \"(%d pág.)\" % len(r.pages))\n except Exception as e:\n print(\" ! pulei\", os.path.basename(c), \"-\", str(e)[:80])\nsaida = os.path.join(os.path.dirname(arqs[0]), \"juntado_\" + datetime.datetime.now().strftime(\"%Y%m%d_%H%M\") + \".pdf\")\nwith open(saida, \"wb\") as f: w.write(f)\nprint(\"\\nJuntei %d arquivo(s), %d página(s): %s\" % (len(arqs), pags, saida))\nabrir_pasta(os.path.dirname(saida))\nprint(\"PRONTO\")\n", "desc": "Escolha vários PDFs e eles viram um só (na ordem do nome).", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ".pdf"}, {"id": "pr-pdf_para_texto", "nome": "📄 PDF para texto", "tipo": "py", "code": "# arquivo: pdf_para_texto.py\n# 📄 PDF para texto — Tira o texto do PDF e salva um .txt do lado, com o número de cada página.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\npypdf = garantir(\"pypdf\")\narq = escolher(\"Escolha o PDF\", [(\"PDF\", \"*.pdf\")])\nif not arq:\n pdfs = sorted([os.path.join(DOWN, a) for a in os.listdir(DOWN) if a.lower().endswith(\".pdf\")], key=os.path.getmtime)\n if not pdfs: print(\"Não achei PDF em\", DOWN); print(\"PRONTO\"); sys.exit()\n arq = pdfs[-1]; print(\"Usei o PDF mais novo:\", arq)\nr = pypdf.PdfReader(arq); partes, vazias = [], 0\nfor i, p in enumerate(r.pages, 1):\n t = (p.extract_text() or \"\").strip()\n if not t: vazias += 1\n partes.append(\"[p. %d]\\n%s\" % (i, t))\nsaida = os.path.splitext(arq)[0] + \".txt\"\nopen(saida, \"w\", encoding=\"utf-8\").write(\"\\n\\n\".join(partes))\nprint(\"%d página(s) -> %s\" % (len(r.pages), saida))\nif vazias: print(\"Atenção: %d página(s) sem texto (são foto/escaneadas — precisam de OCR).\" % vazias)\nprint(\"PRONTO\")\n", "desc": "Tira o texto do PDF e salva um .txt do lado, com o número de cada página.", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ".pdf"}]; window.SK_RECEITA_RODAR = "# arquivo: receitas/_rodar.py — chamado pelo Mini SK: python receitas/_rodar.py NOME [projeto|arquivo CAMINHO...]\nimport os, sys, json, runpy\naqui = os.getcwd()\nos.environ[\"SK_DOWN\"] = os.path.join(aqui, \"saida\"); os.makedirs(os.environ[\"SK_DOWN\"], exist_ok=True)\nnome, modo = sys.argv[1], (sys.argv[2] if len(sys.argv) > 2 else \"\")\nif modo == \"projeto\": os.environ[\"SK_ESCOLHIDOS\"] = json.dumps([os.path.join(aqui, \"_\")])\nelif modo == \"arquivo\": os.environ[\"SK_ESCOLHIDOS\"] = json.dumps([os.path.abspath(x) for x in sys.argv[3:]])\nsys.argv = [nome + \".py\"] + [os.path.abspath(x) for x in sys.argv[3:]] if modo == \"arquivo\" else [nome + \".py\"]\nprint(\"▶ Receita:\", nome, \"| entrada:\", modo or \"(ela pergunta)\", \"| resultado vai para a pasta saida/ do projeto\")\ntry:\n runpy.run_path(os.path.join(aqui, \"receitas\", nome + \".py\"), run_name=\"__main__\")\nexcept SystemExit:\n pass\nprint(\"\\n📥 Pronto. No Mini SK toque em ⬆ Trazer o resultado (pasta saida/).\")\n"; /* 15/12: 🧰 Arrumar ferramentas (versão pronta) */ (function(){var r={"id": "pr-arrumar_ferramentas", "nome": "🧰 Arrumar ferramentas (versão pronta)", "tipo": "py", "onde": "ambos", "aceita": ".zip", "desc": "Projeto com muitas ferramentas HTML (ou o que o 🧩 Montar criou): tira as igualzinhas, fica só a versão mais nova de cada (TSX A/B/C → a C), dá o nome de dentro ao \"download (3)\" e cria a pasta versao-pronta/ limpa: index com cartões + ferramentas/. Nada é apagado do projeto.", "code": "# arquivo: arrumar_ferramentas.py\n# 🧰 Arrumar ferramentas (versão pronta) — Escolha o .zip do projeto com muitas ferramentas HTML (ou o que o 🧩 Montar criou): tira as igualzinhas, fica só a versão mais nova de cada (TSX A/B/C → a C), dá o nome de dentro ao \"download (3)\" e cria a pasta versao-pronta/ limpa (index com cartões + ferramentas/). Nada é apagado.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport re, zipfile, glob\nTEXTO = (\".ts\", \".tsx\", \".js\", \".jsx\", \".mjs\", \".cjs\", \".py\", \".md\", \".json\", \".html\", \".htm\", \".txt\", \".vue\")\nPULAR = re.compile(r\"(^|/)(node_modules|dist|build|\\.git|\\.cache|\\.next|coverage|attached_assets)(/|$)\")\ndef pegar_projeto(titulo):\n \"\"\"Escolhe o .zip (ou a pasta) do projeto. Devolve (nome, {caminho: texto}, pasta_ou_None).\"\"\"\n z = escolher(titulo + \" — escolha o .zip (Cancelar = escolher pasta)\", [(\"ZIP\", \"*.zip\")])\n pasta = None\n if not z:\n pasta = escolher(\"Ou escolha a PASTA do projeto\", pasta=True)\n if not z and not pasta:\n zs = sorted(glob.glob(os.path.join(DOWN, \"*.zip\")), key=os.path.getmtime)\n if not zs: print(\"Não achei .zip em\", DOWN); print(\"PRONTO\"); sys.exit()\n z = zs[-1]; print(\"Usei o .zip mais novo:\", z)\n arqs = {}\n if z:\n nome = os.path.splitext(os.path.basename(z))[0]\n with zipfile.ZipFile(z) as zz:\n ns = [n for n in zz.namelist() if not n.endswith(\"/\")]\n raiz = ns[0].split(\"/\")[0] + \"/\" if ns and all(\"/\" in n and n.split(\"/\")[0] == ns[0].split(\"/\")[0] for n in ns) else \"\"\n for n in ns:\n c = n[len(raiz):]\n if c and c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = zz.read(n).decode(\"utf-8\", \"replace\")\n except Exception: pass\n else:\n nome = os.path.basename(pasta.rstrip(\"/\\\\\"))\n for r, ds, fs in os.walk(pasta):\n for f in fs:\n c = os.path.relpath(os.path.join(r, f), pasta).replace(\"\\\\\", \"/\")\n if c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = open(os.path.join(r, f), encoding=\"utf-8\", errors=\"replace\").read()\n except Exception: pass\n print(\"Projeto:\", nome, \"-\", len(arqs), \"arquivo(s) de código/texto\")\n return nome, arqs, (z or pasta)\ndef linha_de(texto, pos): return texto.count(\"\\n\", 0, pos) + 1\n\nimport json, hashlib, html as H\nnome, A, origem = pegar_projeto(\"Arrumar ferramentas (versão pronta)\")\nMOLDE = ' \\n \\n __TITULO__"
- Usa: 🤖 IA, 📝 Word, 🗜 ZIP, 🧮 Cálculo judicial, 📲 Instalável (PWA)
- Fala com: generativelanguage.googleapis.com, api.groq.com, openrouter.ai, api.openai.com, nodejs.org, git-scm.com
- Algumas funções: esc, pintar, semChiclete, abrir, fechar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### s s i return ti h1 h1 replace g trim filter boolean join const bloco t match s s s if bloco return bloco split n map l l replace s s trim filter l l test l slice join const linhas for const l of t split n slice const m l match s s if m if m trim test m linhas push m trim else if l trim break return linhas slice join function itens t const out const re export s default s async s function s a za z w export s const s a za z w s s async s a za z w s class s a z w def s a z w s g let m while m re exec t out length n length slice function usa p t todos const dir p includes p slice p lastindexof const refs const re import from s import s s require s src href g let m while m re exec t refs push r m html é arquivo não biblioteca if test r test r out push r split slice r startswith join continue let alvo r replace src replace if alvo startswith const partes dir dir split for const s of alvo split if s partes pop else if s partes push s alvo partes join alvo alvo replace const achou todos find x x alvo x replace alvo x alvo index ts x alvo index tsx x alvo index js out push achou alvo return uniq out function rotasde t const out const re b app router get post put delete patch s g let m while m re exec t out push m touppercase m return uniq out slice function chamadasde t const out const re fetch s g let m while m re exec t out push m return uniq out slice ordem quem é usado vem antes de quem usa dependências primeiro function ordenar mods const porpath new map mods map m m path m const feito new set const out const peso dados logica servidor tela estilo const visita m pilha if feito has m path pilha has m path return pilha add m path m usa filter u porpath has u foreach u visita porpath get u pilha feito add m path out push m mods slice sort a b peso a papel peso b papel a path localecompare b path foreach m visita m new set return out function gerar arquivos nome nome nome projeto const todos arquivos filter a pular test a path const paths todos map a a path const cod todos filter a a text null codigo test a path a text length sw service worker workbox js i test a path map a path a path papel papel a path a text desc descricao a path a text replace s itens itens a text usa usa a path a text paths rotas rotasde a text chamadas chamadasde a text linhas a text split n length mods ordenar mods const pacotes uniq mods flatmap m m usa filter u u startswith map u u replace sort const temservidor mods some m m papel servidor m rotas length nome do módulo novo numerado na ordem de montagem let n o que já é locomotiva ou último vagão no original vira o core app do esqueleto mods foreach m if d core app main init inicializacao i test semext m path m papel tela m base true const novos mods filter m m papel estilo m base map m const limpo semext m path replace d const nm js string n padstart slug limpo index m path split slice inicio limpo js n math min n n index html i test a path a text text const tituloapp titulo titulo match mods filter m m papel p length p join tem servidor rotas api temservidor sim veja o passo do servidor não dá para ser só html peças de fora bibliotecas pacotes length pacotes slice join pacotes length nenhuma l push estrutura modular proposta index html a página chama os módulos na ordem css app css o visual js core js a locomotiva cria window app registrar guardar avisar novos foreach m l push m novo padend m desc m papel slice era m path l push js app js o último monta a tela com o que embarcou l push as partes uma por uma l push era vira tipo o que faz usa mods foreach m i l push i m path m novo m novo css app css m papel m desc m itens slice join replace g slice m usa filter u u startswith map base slice join l push l push montar passo a passo cada bloco é um pedido pronto copiar colar na ia l push passo combinar as regras com a ia text vamos recriar o app tituloapp como html modular que abre pelo index html sem servidor e sem nada da replit regras index html chama os arquivos js na ordem antes do js core js cria window app com app registrar modulo app guardar chave valor em indexeddb localstorage e app avisar texto cada arquivo js nn nome js cuida de um assunto começa com function app e termina com window app js app js vem por último e monta a tela com os módulos registrados textos em português do brasil vou pedir um arquivo por vez responda só com o arquivo completo sem cortar nada primeiro crie index html css app css e js core js let passo for const m of novos const deps m usa filter u u startswith map u novos find x x path u novo filter boolean const libs m usa filter u u startswith map u u replace l push passo passo m novo era m path m linhas linhas text l push crie m novo m desc ele faz m desc ele é uma parte de m papel do app m itens length no app original ele tinha estas funções partes m itens join deps length ele usa o que já foi criado em deps join pelo app libs length o original usava as bibliotecas libs join em html puro use a versão de cdn ou faça sem ela se for simples m rotas length no original isto era servidor com as rotas m rotas join em html troque por funções que guardam no aparelho app guardar ou que chamam a ia direto m chamadas length ele chamava estes endereços m chamadas join em html ligue cada um à função equivalente do módulo certo registre com app registrar nome icone abrir devolva só o arquivo completo filter boolean l push passo passo js app js e conferir text crie js app js ele olha app modulos e monta o menu abas com um botão para cada módulo depois me mande o index html atualizado com todos os na ordem certa js core js concat novos map m m novo js app js join l push conferir no final abrir o index html na prévia aparece a tela sem erro console vazio cada botão abre a sua parte fechar e abrir de novo os dados continuam nada com replit repl workspace no código preparar confere pwa deixar instalável apk ou exe esqueleto const esq const scripts js core js concat novos map m m novo js app js esq push path index html text n n n n n tituloapp

**client/public/ferramentas/mini-sk/js/lib/receita-core.js** — 14.8 KB, 139 linhas, 14 funções
- O que faz: "]*>([^ ]*>([\s\S]{2,120}?) /i) || [])[1]; return [ti, h1 && h1.replace(/ ]+>/g, '').trim()].filter(Boolean).join(' — '); } const bloco = t.match(/^\s*\/\*+([\s\S]{10,900}?)\*\//); if (bloco) return bloco[1].split('\n').map((l) => l.replace(/^\s*\*?\s?/, '').trim()).filter((l) => l && !/^=+$/.test(l)).slice(0, 4).join(' '); const linhas = []; for (const l of t.split('\n').slice(0, 12)) { const m = l.match(/^\s*(\/\/|#)\s?(.*)$/); if (m) { if (m[2].trim() && !/^[=\-]+$/.test(m[2])) linhas.push(m[2].trim()); } else if (l.trim()) break; } return linhas.slice(0, 3).join(' '); } function itens(t) { const out = []; const re = /(?:export\s+(?:default\s+)?)?(?:async\s+)?function\s+([A-Za-z_$][\w$]*)|(?:export\s+)?const\s+([A-Za-z_$][\w$]*)\s*=\s*(?:async\s*)?(?:\([^)]*\)|[A-Za-z_$][\w$]*)\s*=>|class\s+([A-Z][\w$]*)|def\s+([a-z_]\w*)\s*\(/g; let m; while ((m = re.exec(t)) && out.length n.length > 2).slice(0, 18); } function usa(p, t, todos) { const dir = p.includes('/') ? p.slice(0, p.lastIndexOf('/')) : ''; const refs = []; const re = /(?:import[^'"]*from\s*|import\s*\(\s*|require\(\s*| ]+src=| ]+href=)['"]([^'"]+)['"]/g; let m; while ((m = re.exec(t))) refs.push({ r: m[1], html: /^ é arquivo, não biblioteca if (!/^[.\/@~]/.test(r) || (/^@(?!\/)/.test(r))) { out.push('📦 ' + r.split('/').slice(0, r.startsWith('@') ? 2 : 1).join('/')); continue; } let alvo = r.replace(/^@\//, 'src/').replace(/^~\//, ''); if (alvo.startsWith('.')) { const partes = (dir ? dir.split('/') : []); for (const s of alvo.split('/')) { if (s === '..') partes.pop(); else if (s !== '.') partes.push(s); } alvo = partes.join('/'); } alvo = alvo.replace(/^\//, ''); const achou = todos.find((x) => x === alvo || x.replace(/\.[^./]+$/, '') === alvo || x === alvo + '/index.ts' || x === alvo + '/index.tsx' || x === alvo + '/index.js'); out.push(achou || alvo); } return uniq(out); } function rotasDe(t) { const out = []; const re = /\b(?:app|router)\.(get|post|put|delete|patch)\(\s*['"`]([^'"`]+)/g; let m; while ((m = re.exec(t))) out.push(m[1].toUpperCase() + ' ' + m[2]); return uniq(out).slice(0, 30); } function chamadasDe(t) { const out = []; const re = /fetch\(\s*[`'"]([^`'"]+)/g; let m; while ((m = re.exec(t))) out.push(m[1]); return uniq(out).slice(0, 20); } // ordem: quem é usado vem antes de quem usa (dependências primeiro) function ordenar(mods) { const porPath = new Map(mods.map((m) => [m.path, m])); const feito = new Set(); const out = []; const PESO = { dados: 0, logica: 1, servidor: 2, tela: 3, estilo: 4 }; const visita = (m, pilha) => { if (feito.has(m.path) || pilha.has(m.path)) return; pilha.add(m.path); m.usa.filter((u) => porPath.has(u)).forEach((u) => visita(porPath.get(u), pilha)); feito.add(m.path); out.push(m); }; mods.slice().sort((a, b) => PESO[a.papel] - PESO[b.papel] || a.path.localeCompare(b.path)).forEach((m) => visita(m, new Set())); return out; } function gerar(arquivos, nome) { nome = nome || 'Projeto'; const todos = arquivos.filter((a) => !PULAR.test(a.path)); const paths = todos.map((a) => a.path); const cod = todos.filter((a) => a.text != null && CODIGO.test(a.path) && a.text.length !/(^|\/)(sw|service-?worker|workbox[^/]*)\.js$/i.test(a.path)).map((a) => ({ path: a.path, papel: papel(a.path, a.text), desc: descricao(a.path, a.text).replace(/[.\s]+$/, ''), itens: itens(a.text), usa: usa(a.path, a.text, paths), rotas: rotasDe(a.text), chamadas: chamadasDe(a.text), linhas: a.text.split('\n').length })); mods = ordenar(mods); const pacotes = uniq(mods.flatMap((m) => m.usa.filter((u) => u.startsWith('📦 ')).map((u) => u.replace('📦 ', '')))).sort(); const temServidor = mods.some((m) => m.papel === 'servidor' && m.rotas.length); // nome do módulo novo (numerado, na ordem de montagem) let n = 10; // o que já é "locomotiva" ou "último vagão" no original vira o 00-core / 99-app do esqueleto mods.forEach((m) => { if (/^(\d+-)?(core|app|main|init|inicializacao)$/i.test(semExt(m.path)) && m.papel !== 'tela') m.base = true; }); const novos = mods.filter((m) => m.papel !== 'estilo' && !m.base).map((m) => { const limpo = semExt(m.path).replace(/^\d+[-_]/, ''); const nm = 'js/' + String(n).padStart(2, '0') + '-' + slug(limpo === 'index' ? m.path.split('/').slice(-2, -1)[0] || 'inicio' : limpo) + '.js'; n = Math.min(98, n + (n /(^|\/)index\.html?$/i.test(a.path) && a.text) || {}).text; const tituloApp = (titulo && (titulo.match(/ ]*>([^ mods.filter((m) => m.papel === p).length + ' ' + p).join(', ') + ')', '- **Tem servidor (rotas /api):** ' + (temServidor ? 'sim — veja o passo do servidor' : 'não — dá para ser só HTML'), '- **Peças de fora (bibliotecas):** ' + (pacotes.length ? pacotes.slice(0, 30).join(', ') + (pacotes.length > 30 ? '…' : '') : 'nenhuma'), ''); L.push('## 2. Estrutura modular proposta', '', '```', 'index.html ← a página; chama os módulos NA ORDEM', 'css/app.css ← o visual', 'js/00-core.js ← a "locomotiva": cria window.APP (registrar, guardar, avisar)'); novos.forEach((m) => L.push(m.novo.padEnd(22) + '← ' + (m.desc || m.papel).slice(0, 70) + ' (era ' + m.path + ')')); L.push('js/99-app.js ← o último: monta a tela com o que embarcou', '```', ''); L.push('## 3. As partes, uma por uma', ''); L.push('| # | Era | Vira | Tipo | O que faz | Usa |', '|---|---|---|---|---|---|'); mods.forEach((m, i) => L.push('| ' + (i + 1) + ' | `' + m.path + '` | ' + (m.novo ? '`' + m.novo + '`' : 'css/app.css') + ' | ' + m.papel + ' | ' + (m.desc || (m.itens.slice(0, 4).join(', ') || '—')).replace(/\|/g, '/').slice(0, 90) + ' | ' + (m.usa.filter((u) => !u.startsWith('📦')).map(base).slice(0, 4).join(', ') || '—') + ' |')); L.push(''); L.push('## 4. Montar passo a passo (cada bloco é um pedido pronto: 📋 Copiar → colar na IA)', ''); L.push('### Passo 0 — combinar as regras com a IA', '', '```text', 'Vamos recriar o app "' + tituloApp + '" como HTML MODULAR, que abre pelo index.html, sem servidor e sem nada da Replit.', 'Regras: (1) index.html chama os arquivos js/ na ordem, antes do ; (2) js/00-core.js cria window.APP com APP.registrar(modulo), APP.guardar(chave, valor) em IndexedDB/localStorage e APP.avisar(texto); (3) cada arquivo js/NN-nome.js cuida de UM assunto, começa com (function (APP) { e termina com })(window.APP); (4) js/99-app.js vem por último e monta a tela com os módulos registrados; (5) textos em português do Brasil.', 'Vou pedir UM arquivo por vez. Responda só com o arquivo completo, sem cortar nada. Primeiro: crie index.html, css/app.css e js/00-core.js.', '```', ''); let passo = 1; for (const m of novos) { const deps = m.usa.filter((u) => !u.startsWith('📦')).map((u) => (novos.find((x) => x.path === u) || {}).novo).filter(Boolean); const libs = m.usa.filter((u) => u.startsWith('📦')).map((u) => u.replace('📦 ', '')); L.push('### Passo ' + passo++ + ' — `' + m.novo + '` (era `' + m.path + '`, ' + m.linhas + ' linhas)', '', '```text'); L.push(...['Crie ' + m.novo + '. ' + (m.desc ? 'Ele faz: ' + m.desc + '.' : 'Ele é uma parte de ' + m.papel + ' do app.'), m.itens.length ? 'No app original ele tinha estas funções/partes: ' + m.itens.join(', ') + '.' : '', deps.length ? 'Ele usa o que já foi criado em: ' + deps.join(', ') + ' (pelo APP).' : '', libs.length ? 'O original usava as bibliotecas ' + libs.join(', ') + ': em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).' : '', m.rotas.length ? 'No original isto era SERVIDOR com as rotas ' + m.rotas.join(', ') + '. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.' : '', m.chamadas.length ? 'Ele chamava estes endereços: ' + m.chamadas.join(', ') + '. Em HTML, ligue cada um à função equivalente do módulo certo.' : '', 'Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.'].filter(Boolean), '```', ''); } L.push('### Passo ' + passo++ + ' — `js/99-app.js` e conferir', '', '```text', 'Crie js/99-app.js: ele olha APP.modulos e monta o menu/abas com um botão para cada módulo. Depois, me mande o index.html atualizado com todos os na ordem certa: ' + ['js/00-core.js'].concat(novos.map((m) => m.novo), ['js/99-app.js']).join(', ') + '.', '```', ''); L.push('## 5. Conferir no final', '', '- [ ] Abrir o index.html na prévia: aparece a tela sem erro (▤ console vazio)?', '- [ ] Cada botão abre a sua parte?', '- [ ] Fechar e abrir de novo: os dados continuam?', '- [ ] Nada com "replit", "REPL_", "@workspace" no código (🏗️ Preparar confere).', '- [ ] 📱 PWA → deixar instalável; 📦 APK ou 🖥️ .exe.', ''); // esqueleto const esq = []; const scripts = ['js/00-core.js'].concat(novos.map((m) => m.novo), ['js/99-app.js']); esq.push({ path: 'index.html', text: ' \n \n \n \n \n ' + tituloApp + '"
- Usa: 💾 Salva no aparelho
- Algumas funções: slug, base, semExt, uniq, papel, descricao, itens, usa, rotasDe, chamadasDe, ordenar, visita, gerar, titulo
- 🚨 Tem marca da Replit (pode parar fora de lá).

### saldo

**client/public/ferramentas/mini-juridico/js/11-saldo.js** — 3.4 KB, 47 linhas, 3 funções
- O que faz: "========================================================================="
- Algumas funções: modeloDe, tok, chip

### saldo e preço comum ao ai studio e ao meu chat (5 versões)

**client/public/ferramentas/mini-sk/js/lib/saldo-comum.js** ⭐ mais completa — 9.7 KB, 98 linhas, 17 funções
- O que faz: "💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12)"
- Usa: 🤖 IA, 💾 Salva no aparelho
- Fala com: openrouter.ai
- Algumas funções: ler, gravar, prov, norm, dolar, geminiPago, preco, registrar, fmt, reais, fmtR, restante, linha, atualizarPrecos, esc

**client/public/ferramentas/ai-studio/js/saldo-comum.js** — 9.7 KB, 98 linhas, 17 funções
- O que faz: "💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12)"
- Usa: 🤖 IA, 💾 Salva no aparelho
- Fala com: openrouter.ai
- Algumas funções: ler, gravar, prov, norm, dolar, geminiPago, preco, registrar, fmt, reais, fmtR, restante, linha, atualizarPrecos, esc

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/saldo-comum.js** — 9.7 KB, 98 linhas, 17 funções
- O que faz: "💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12)"
- Usa: 🤖 IA, 💾 Salva no aparelho
- Fala com: openrouter.ai
- Algumas funções: ler, gravar, prov, norm, dolar, geminiPago, preco, registrar, fmt, reais, fmtR, restante, linha, atualizarPrecos, esc

**client/public/ferramentas/meu-chat/js/lib/saldo-comum.js** — 9.7 KB, 98 linhas, 17 funções
- O que faz: "💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12)"
- Usa: 🤖 IA, 💾 Salva no aparelho
- Fala com: openrouter.ai
- Algumas funções: ler, gravar, prov, norm, dolar, geminiPago, preco, registrar, fmt, reais, fmtR, restante, linha, atualizarPrecos, esc

**client/public/ferramentas/mini-juridico/js/lib/saldo-comum.js** — 9.7 KB, 98 linhas, 17 funções
- O que faz: "💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12)"
- Usa: 🤖 IA, 💾 Salva no aparelho
- Fala com: openrouter.ai
- Algumas funções: ler, gravar, prov, norm, dolar, geminiPago, preco, registrar, fmt, reais, fmtR, restante, linha, atualizarPrecos, esc

### salvar salvar tudo num lugar só bem à vista botão lá em cima

**client/public/ferramentas/um-por-um/js/59-salvar.js** — 8.3 KB, 67 linhas, 8 funções
- O que faz: "59-salvar (26/12) · 💾 SALVAR — tudo num lugar só, bem à vista (botão lá em cima"
- Usa: 💾 Salva no aparelho, 📂 Abre arquivos
- Fala com: github.com
- Algumas funções: $, convMD, mdParaConversa, painel, st, b64, um, trab

### saúde do computador só no mini sk para pc

**client/public/ferramentas/mini-sk/js/86g-saude-pc.js** — 10.8 KB, 123 linhas, 9 funções
- O que faz: "🩺 Saúde do computador (só no Mini SK para PC)."
- Algumas funções: esc, css, barra, pintar, peca, resumoTexto, analisar, montar, msg

### scanner pro detecção completa

**client/public/ferramentas/cacabug/ferramentas/scanner-pro.js** — 23.1 KB, 3 linhas, 2 funções
- O que faz: "Scanner Pro - Detecção Completa" — telas/seções: 🔍 Scanner Pro - Detecção Completa (SEM SLICE!) · 📁 Carregar (ZIP/TAR/TGZ/GZ) · 🤖 Auto-Detecção (Top 10 Problemas) · 🔎 Buscar por Nome · 📋 Regras Customizáveis — botões: 📁 Upload · 🤖 Auto-Detect · 🔎 Buscar · 📋 Regras · 🔗 Proxy API · 🔴 Análise Completa · ⚡ Scan Rápido · 🗑️ Limpar · 🔍 Detectar Agora · 🔍 Buscar
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Fala com: api.exemplo.com, cors-anywhere.herokuapp.com, api.allorigins.win, jsonp.afeld.me, thingproxy.freeboard.io
- Algumas funções: inputs, escolhe

### schema

**shared/schema.ts** — 12.3 KB, 254 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### scroll area

**client/src/components/ui/scroll-area.tsx** — 1.6 KB, 47 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### search

**client/public/ferramentas/mini-sk/js/70-search.js** — 5.8 KB, 119 linhas, 6 funções
- O que faz: "========================================================================="
- Algumas funções: fs, build, makeRegex, includeFilter, search, replaceAll
- 🚨 Tem marca da Replit (pode parar fora de lá).

### seção hash

**client/src/pages/assinatura.tsx** — 16.1 KB, 361 linhas, 7 funções
- O que faz: "Seção hash"
- Algumas funções: AssinaturaPage, handleGerarHash, handleAutorizarBirdId, handleAssinarBirdId, handleCarregarLista, handleVerificar, copyToClipboard

### segredos reconhece chaves secretas para elas não irem parar no chat (3 versões)

**client/public/ferramentas/mini-juridico/js/lib/segredos.js** ⭐ mais completa — 2.5 KB, 47 linhas, 4 funções
- O que faz: "🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat"
- Usa: ☁️ Banco online
- Algumas funções: papelJwt, achar, tampar, ehSecreta

**client/public/ferramentas/cacabug/ferramentas/ai-studio/lib/segredos.js** — 2.5 KB, 47 linhas, 4 funções
- O que faz: "🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat"
- Usa: ☁️ Banco online
- Algumas funções: papelJwt, achar, tampar, ehSecreta

**client/public/ferramentas/meu-chat/js/lib/segredos.js** — 2.5 KB, 47 linhas, 4 funções
- O que faz: "🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat"
- Usa: ☁️ Banco online
- Algumas funções: papelJwt, achar, tampar, ehSecreta

### selar

**client/public/ferramentas/mini-sk/js/lib/selar.js** — 5.6 KB, 94 linhas, 9 funções
- O que faz: "========================================================================="
- Algumas funções: add64, add64c, g, compress, blake2b, b64para, paraB64, selar, abrir

### select

**client/src/components/ui/select.tsx** — 5.6 KB, 160 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### sem chiclete tira o esticar sem travar

**client/public/ferramentas/cacabug/ferramentas/sem-chiclete.js** — 14.4 KB, 3 linhas, 7 funções
- O que faz: "Sem Chiclete — tira o esticar sem travar" — telas/seções: 🫧 Sem Chiclete — botões: 📂 Escolher o projeto (.zip ou .html) · ✅ Consertar e baixar · 📤 Enviar (Drive, WhatsApp…)
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: rola, $, esc, analisar, consertar, pintar, baixar

### separator

**client/src/components/ui/separator.tsx** — 756 B, 30 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### service worker js gerado pelo mini sk em (2 versões)

**service-worker.js** ⭐ mais completa — 62.7 KB, 998 linhas, 0 funções
- O que faz: "service-worker.js — gerado pelo Mini SK em 27/12/2026, 17:44:59"
- Usa: 📝 Word, 🗜 ZIP, ⚖️ DJEN/CNJ/tribunal, 📲 Instalável (PWA)
- Bibliotecas: JSZip, highlight.js
- 🔑 Tem chave ou senha ESCRITA no código — troque a chave e tire do arquivo antes de publicar.
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/service-worker.js** — 54.6 KB, 923 linhas, 0 funções
- O que faz: "service-worker.js — gerado pelo Mini SK em 27/12/2026, 17:44:45"
- Usa: 📝 Word, 🗜 ZIP, ⚖️ DJEN/CNJ/tribunal, 📲 Instalável (PWA)
- Bibliotecas: JSZip, highlight.js
- 🔑 Tem chave ou senha ESCRITA no código — troque a chave e tire do arquivo antes de publicar.
- 🚨 Tem marca da Replit (pode parar fora de lá).

### settings

**client/src/pages/tramitacao.tsx** — 42.0 KB, 830 linhas, 4 funções
- O que faz: "── Settings ─────────────────────────────────────────────────────────────"
- Fala com: planilha.tramitacaointeligente.com.br
- Algumas funções: fmt, fmtPhone, TramitacaoPage, handleTestConnection

### sheet

**client/src/components/ui/sheet.tsx** — 4.2 KB, 141 linhas, 2 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: SheetHeader, SheetFooter

### side effects this could be extracted into a dismisstoast action

**client/src/hooks/use-toast.ts** — 3.8 KB, 192 linhas, 7 funções
- O que faz: "! Side effects ! - This could be extracted into a dismissToast() action,"
- Algumas funções: genId, addToRemoveQueue, dispatch, toast, update, dismiss, useToast

### sk backup (2 versões)

**client/public/ferramentas/mini-juridico/js/lib/sk-backup.js** ⭐ mais completa — 18.8 KB, 192 linhas, 24 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP, 🐙 GitHub, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: api.github.com
- Algumas funções: cfg, salvarCfg, esc, tam, b64, unb64, gh, repo, porArquivo, pegarArquivo, guardar, listar, abrirBackup, arquivosDoJSON, ext
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/mini-sk/js/lib/sk-backup.js** — 18.8 KB, 192 linhas, 24 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP, 🐙 GitHub, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: api.github.com
- Algumas funções: cfg, salvarCfg, esc, tam, b64, unb64, gh, repo, porArquivo, pegarArquivo, guardar, listar, abrirBackup, arquivosDoJSON, ext
- 🚨 Tem marca da Replit (pode parar fora de lá).

### sk banco

**client/public/ferramentas/mini-sk/js/lib/sk-banco.js** — 9.0 KB, 125 linhas, 10 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Algumas funções: uid, abrirIDB, op, p, ponte, chamar, abrir, tabela, b64, chave

### sk jurídico assistente ia (2 versões)

**client/404.html** ⭐ mais completa — 4.8 KB, 58 linhas, 2 funções
- O que faz: "SK Jurídico — Assistente IA"
- Usa: ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho, 📲 Instalável (PWA)
- Algumas funções: desligar, rol
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/index.html** — 4.8 KB, 58 linhas, 2 funções
- O que faz: "SK Jurídico — Assistente IA"
- Usa: ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho, 📲 Instalável (PWA)
- Algumas funções: desligar, rol
- 📎 Depende de arquivos .js separados (precisa deles junto).

### sk jurídico filestorage armazenamento local em arquivo json

**server/file-storage.ts** — 12.6 KB, 328 linhas, 1 funções
- O que faz: "* SK Jurídico — FileStorage: armazenamento local em arquivo JSON"
- Algumas funções: getDataFilePath

### sk jurídico html

**client/public/ferramentas/mini-juridico/index.html** — 8.5 KB, 112 linhas, 5 funções
- O que faz: "SK Jurídico HTML" — botões: 🌙 · 🔑 sem chave · 🎙 Conversar · 💾 Backup · ⚡ Processar · ✏️ Editor · 💬 Conversa · 📁 Documentos · 👥 Clientes · 🗄 Meus dados
- Usa: 📝 Word, 🗜 ZIP, 💾 Salva no aparelho, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Algumas funções: desligar, rol, desligar, rol, m
- 🚨 Tem marca da Replit (pode parar fora de lá).
- 📎 Depende de arquivos .js separados (precisa deles junto).

### sk jurídico html online js modo online igual à replit

**client/public/ferramentas/mini-juridico/js/12-online.js** — 9.1 KB, 123 linhas, 14 funções
- O que faz: "SK Jurídico HTML — 12-online.js · ☁️ MODO ONLINE (IGUAL À REPLIT) (19/11)"
- Usa: ☁️ Banco online, 💾 Salva no aparelho
- Algumas funções: conta, ligado, neon, conn, limpaCache, nLista, nPega, nGrava, linhaDe, pendente, subirPendentes, liberar, subirOQueSoTemAqui, ocupa
- 🚨 Tem marca da Replit (pode parar fora de lá).

### sk jurídico ia capacitor config

**capacitor.config.ts** — 2.3 KB, 90 linhas, 0 funções
- O que faz: "* SK Jurídico IA — Capacitor Config v1.7.0"
- Fala com: sk-juridico.meudominio.com.br

### sk jurídico ia electron main process

**electron/main-antigo-1.7.0.js** — 9.9 KB, 335 linhas, 8 funções
- O que faz: "* SK Jurídico IA — Electron Main Process"
- Fala com: github.com
- Algumas funções: getResourcePath, startApiServer, waitForApi, check, createWindow, buildMenu, showAbout, createTray
- 🚨 Tem marca da Replit (pode parar fora de lá).

### sk jurídico modo colaborativo

**client/src/pages/colaborativo.tsx** — 17.0 KB, 450 linhas, 9 funções
- O que faz: "* SK Jurídico v1.6.0 — Modo Colaborativo"
- Usa: 💾 Salva no aparelho
- Algumas funções: ColaborativoPage, createRoom, joinRoom, connectSSE, leaveRoom, handleDocChange, copiarLinkSala, copiarIdSala, joinById

### sk jurídico modo colaborativo sse rest

**server/routes/colaborativo.ts** — 8.5 KB, 262 linhas, 2 funções
- O que faz: "* SK Jurídico v1.6.0 — Modo Colaborativo (SSE + REST)"
- Algumas funções: broadcast, roomToPublic

### sk jurídico preload electron

**electron/antigo-preload.js** — 1.7 KB, 61 linhas, 0 funções
- O que faz: "* SK Jurídico — Preload Electron"

### sk jurídico service worker

**client/public/sw.js** — 6.2 KB, 201 linhas, 2 funções
- O que faz: "* SK Jurídico — Service Worker v1.7.0"
- Usa: 📲 Instalável (PWA)
- Algumas funções: networkFirstWithCache, cacheFirstWithNetwork

### sk jurídico versão simplificada a tela

**vite.config.ts** — 1.6 KB, 43 linhas, 0 funções
- O que faz: "⚖️ SK Jurídico 1.7.1 (versão simplificada) — a TELA."
- Bibliotecas: Tailwind

### sk juridico y

**index.html** — 7.9 KB, 83 linhas, 6 funções
- O que faz: "SK-Juridico-1-7-6-24-12-Y" — telas/seções: SK-Juridico-1-7-6-24-12-Y — botões: 📥 Instalar app
- Usa: 💾 Salva no aparelho, 📲 Instalável (PWA)
- Algumas funções: desligar, rol, rec, esc, card, show

### sk mapa (2 versões)

**client/public/ferramentas/cacabug/ferramentas/sk-mapa.js** ⭐ mais completa — 273.1 KB, 3 linhas, 279 funções
- O que faz: "🗺 SK Mapa" — telas/seções: Título · Importar · Projetos guardados · Arquivos de ' + E(M.S.nome) + ' · ' + E(p) + ' — botões: 📁 Projeto · ✨ Criar · 🗺 Mapa · 🤖 IA · 📒 Notas · 👁 Prévia · ⌨ Terminal · ⚙️ · 📋 · ⬇
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 🗜 ZIP, 🐙 GitHub, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📷 Câmera, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, api.github.com, api.groq.com, openrouter.ai, api.deepseek.com, api.openai.com, generativelanguage.googleapis.com, api.anthropic.com
- Algumas funções: desligar, rol, s, u, o, h, A, n, s, n, f, s, n, s, h
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/sk-mapa.html** — 267.4 KB, 1419 linhas, 279 funções
- O que faz: "🗺 SK Mapa" — telas/seções: Título · Importar · Projetos guardados · Arquivos de ' + E(M.S.nome) + ' · ' + E(p) + ' — botões: 📁 Projeto · ✨ Criar · 🗺 Mapa · 🤖 IA · 📒 Notas · 👁 Prévia · ⌨ Terminal · ⚙️ · 📋 · ⬇
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 🗜 ZIP, 🐙 GitHub, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📷 Câmera, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, api.github.com, api.groq.com, openrouter.ai, api.deepseek.com, api.openai.com, generativelanguage.googleapis.com, api.anthropic.com
- Algumas funções: desligar, rol, s, u, o, h, A, n, s, n, f, s, n, s, h
- 🚨 Tem marca da Replit (pode parar fora de lá).

### sk oficina jurídica maikon caldeira

**client/public/ferramentas/cacabug/ferramentas/oficina-v4.js** — 44.2 KB, 3 linhas, 36 funções
- O que faz: "SK Oficina Jurídica v4 - Maikon Caldeira" — telas/seções: \n SK Oficina Jurídica Unificada v4 \n · Carregar Projeto Local (ZIP ou APK) · 🌐 Baixar Repositório do GitHub · 🔎 Extrator de Sites e Cálculos Jurídicos · \n 📁 Arquivos do Projeto \n 0 \n — botões: 📥 Importar ZIP/APK · 🔎 Extrator Web · 📂 Editor · 🛡️ Scanner · 🔗 Combinar Apps · Baixar e Processar Repositório · Extrair Site · TJMG · STJ · STF
- Usa: 🗜 ZIP, ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho
- Bibliotecas: JSZip, Tailwind
- Fala com: cdn.tailwindcss.com, github.com, www.tjmg.jus.br, www.stj.jus.br, www.stf.jus.br, www.calculojuridico.com.br, api.allorigins.win, corsproxy.io, api.codetabs.com, codeload.github.com
- Algumas funções: showSection, showLoader, hideLoader, processZip, loadFromGitHub, renderFileList, checkSingleFileIsDirty, openFile, filterFiles, saveCurrentFileChanges, downloadModifiedZip, setExtractorUrl, fetchViaProxy, runWebExtractor, showExtSubTab
- 🚨 Tem marca da Replit (pode parar fora de lá).

### sk porteiro

**client/public/sk-porteiro.js** — 28.1 KB, 316 linhas, 25 funções
- O que faz: "========================================================================="
- Usa: 🤖 IA, 📄 PDF, 📝 Word, ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho
- Bibliotecas: pdf.js, mammoth
- Fala com: openrouter.ai, api.perplexity.ai, api.groq.com, api.openai.com, api.x.ai, api.mistral.ai, api.together.xyz, generativelanguage.googleapis.com, api.anthropic.com, cdn.jsdelivr.net, api-publica.datajud.cnj.jus.br
- Algumas funções: anotar, lerT, gravarT, lerO, gravarO, novoId, agora, json, erro, chaves, provedorDaChave, chave, mascarar, montarPedido, escolherIA
- 🚨 Tem marca da Replit (pode parar fora de lá).

### sk um por um (5 versões)

**client/public/ferramentas/cacabug/ferramentas/um-por-um/index.html** ⭐ mais completa — 480.7 KB, 1796 linhas, 400 funções
- O que faz: "SK Um por Um" — telas/seções: 📁 Projeto · '+U.esc(U.proj.nome)+' · '+n+' · '+U.esc(k)+' · 🧭 Mapa — botões: 💾 Salvar · 🌙 · 📁 Projeto · 🧭 Mapa · 🔁 Converter · 👁 Prévia · ⌨️ Terminal · 🧰 Kit · 📒 Receitas · 🤖 IA
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 🗜 ZIP, 🐙 GitHub, 💾 Salva no aparelho, 📂 Abre arquivos, 📷 Câmera, 📲 Instalável (PWA)
- Bibliotecas: JSZip, React, Tailwind
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, api.github.com, raw.githubusercontent.com, api.groq.com, generativelanguage.googleapis.com, openrouter.ai, api.deepseek.com, api.anthropic.com, api.openai.com, openapi.monica.im, cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com, unpkg.com
- Algumas funções: desligar, rol, s, u, o, h, A, n, s, n, f, s, n, s, h
- 🚨 Tem marca da Replit (pode parar fora de lá).
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/cacabug/ferramentas/um-por-um.js** — 490.2 KB, 3 linhas, 400 funções
- O que faz: "SK Um por Um" — telas/seções: 📁 Projeto · '+U.esc(U.proj.nome)+' · '+n+' · '+U.esc(k)+' · 🧭 Mapa — botões: 💾 Salvar · 🌙 · 📁 Projeto · 🧭 Mapa · 🔁 Converter · 👁 Prévia · ⌨️ Terminal · 🧰 Kit · 📒 Receitas · 🤖 IA
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 🗜 ZIP, 🐙 GitHub, 💾 Salva no aparelho, 📂 Abre arquivos, 📷 Câmera
- Bibliotecas: JSZip, React, Tailwind
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, api.github.com, raw.githubusercontent.com, api.groq.com, generativelanguage.googleapis.com, openrouter.ai, api.deepseek.com, api.anthropic.com, api.openai.com, openapi.monica.im, cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com, unpkg.com
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/cacabug/js/lib/chat-oficial.js** — 490.0 KB, 3 linhas, 400 funções
- O que faz: "SK Um por Um" — telas/seções: 📁 Projeto · '+U.esc(U.proj.nome)+' · '+n+' · '+U.esc(k)+' · 🧭 Mapa — botões: 💾 Salvar · 🌙 · 📁 Projeto · 🧭 Mapa · 🔁 Converter · 👁 Prévia · ⌨️ Terminal · 🧰 Kit · 📒 Receitas · 🤖 IA
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 🗜 ZIP, 🐙 GitHub, 💾 Salva no aparelho, 📂 Abre arquivos, 📷 Câmera
- Bibliotecas: JSZip, React, Tailwind
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, api.github.com, raw.githubusercontent.com, api.groq.com, generativelanguage.googleapis.com, openrouter.ai, api.deepseek.com, api.anthropic.com, api.openai.com, openapi.monica.im, cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com, unpkg.com
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/mini-juridico/ferramentas/um-por-um.html** — 90.9 KB, 923 linhas, 83 funções
- O que faz: "SK Um por Um" — telas/seções: 📁 Projeto · ' + U.esc(U.proj.nome) + ' · ' + n + ' (' + g[n].length + ') · ' + U.esc(k) + ' · 🧭 Mapa — botões: 🌙 · 📁 Projeto · 🧭 Mapa · 🔁 Converter · 👁 Prévia · ⌨️ Terminal · 🤖 IA · 💾 · 📥 Puxar · 📋 Meus repositórios
- Usa: 🤖 IA, 🗜 ZIP, 🐙 GitHub, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip, Tailwind
- Fala com: cdnjs.cloudflare.com, api.github.com, raw.githubusercontent.com, api.groq.com, generativelanguage.googleapis.com, openrouter.ai, api.deepseek.com, api.anthropic.com, api.openai.com, openapi.monica.im, cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com
- Algumas funções: desligar, rol, desligar, rol, abrir, lerZip, importar, ghTok, gh, b64txt, importarRepo, pega, ligarGH, $, ir
- 🚨 Tem marca da Replit (pode parar fora de lá).
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/um-por-um/index.html** — 4.2 KB, 67 linhas, 2 funções
- O que faz: "SK Um por Um" — botões: 💾 Salvar · 🌙 · 📁 Projeto · 🧭 Mapa · 🔁 Converter · 👁 Prévia · ⌨️ Terminal · 🧰 Kit · 📒 Receitas · 🤖 IA
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Algumas funções: desligar, rol
- 🚨 Tem marca da Replit (pode parar fora de lá).
- 📎 Depende de arquivos .js separados (precisa deles junto).

### skeleton

**client/src/components/ui/skeleton.tsx** — 266 B, 16 linhas, 1 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: Skeleton

### slider

**client/src/components/ui/slider.tsx** — 1.0 KB, 27 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### snippets

**server/routes/crud.ts** — 12.7 KB, 247 linhas, 0 funções
- O que faz: "── Snippets ────────────────────────────────────────────────────────────────"

### sonner

**client/src/components/ui/sonner.tsx** — 894 B, 32 linhas, 1 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: Toaster

### spinner

**client/src/components/ui/spinner.tsx** — 331 B, 17 linhas, 1 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: Spinner

### status

**client/src/pages/status.tsx** — 11.2 KB, 259 linhas, 4 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: StatusBadge, ConfigBadge, StatusPage, load

### status e health check estendido

**server/routes/status.ts** — 7.2 KB, 196 linhas, 2 funções
- O que faz: "* Status e Health Check Estendido"
- Usa: ⚖️ DJEN/CNJ/tribunal, ☁️ Banco online
- Bibliotecas: Firebase
- Fala com: api-publica.datajud.cnj.jus.br, apiv2.birdid.com.br, www.googleapis.com, fcm.googleapis.com
- Algumas funções: uptimeFormatted, checkProvider

### supabase embutido projeto do maikon conta maikonmg1 hotmail (2 versões)

**client/public/ferramentas/mini-juridico/js/nuvem-embutida.js** ⭐ mais completa — 847 B, 11 linhas, 0 funções
- O que faz: "☁️ SUPABASE EMBUTIDO (17/11 · 20/11: projeto do Maikon, conta maikonmg1@hotmail."
- Usa: ☁️ Banco online
- Fala com: shskwmhqxvkvsjifnyry.supabase.co, abcdxyz.supabase.co

**client/public/ferramentas/meu-chat/js/nuvem-embutida.js** — 842 B, 11 linhas, 0 funções
- O que faz: "☁️ SUPABASE EMBUTIDO (17/11 · 20/11: projeto do Maikon, conta maikonmg1@hotmail."
- Usa: ☁️ Banco online
- Fala com: shskwmhqxvkvsjifnyry.supabase.co, abcdxyz.supabase.co

### sw (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/estudio-historias/sw.js** ⭐ mais completa — 1.3 KB, 10 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 📲 Instalável (PWA)

**client/public/ferramentas/laboratorio-sk/ferramentas/navegador-sk/sw.js** — 918 B, 9 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 📲 Instalável (PWA)

### switch

**client/src/components/ui/switch.tsx** — 1.1 KB, 28 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### syncstorage persistência local robusta

**client/src/lib/sync-storage.ts** — 8.5 KB, 271 linhas, 2 funções
- O que faz: "* SyncStorage — Persistência local robusta"
- Usa: 💾 Salva no aparelho
- Algumas funções: openDb, initSyncStorage

### table

**client/src/components/ui/table.tsx** — 2.8 KB, 121 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### tabs

**client/src/components/ui/tabs.tsx** — 1.8 KB, 54 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### tema trocar as cores do app o mesmo arquivo em todos os apps do ma (4 versões)

**client/public/ferramentas/mini-sk/js/tema.js** ⭐ mais completa — 5.8 KB, 61 linhas, 8 funções
- O que faz: "🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os apps do Ma"
- Usa: 💾 Salva no aparelho
- Algumas funções: lerTam, celular, aplicarTam, ler, aplicar, menu, fora, botao

**client/public/ferramentas/cacabug/js/tema.js** — 3.6 KB, 44 linhas, 5 funções
- O que faz: "🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os apps do Ma"
- Usa: 💾 Salva no aparelho
- Algumas funções: ler, aplicar, menu, fora, botao

**client/public/ferramentas/laboratorio-sk/ferramentas/laboratorio-projetos/js/tema.js** — 3.6 KB, 44 linhas, 5 funções
- O que faz: "🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os apps do Ma"
- Usa: 💾 Salva no aparelho
- Algumas funções: ler, aplicar, menu, fora, botao

**client/public/ferramentas/mini-juridico/js/tema.js** — 3.6 KB, 44 linhas, 5 funções
- O que faz: "🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os apps do Ma"
- Usa: 💾 Salva no aparelho
- Algumas funções: ler, aplicar, menu, fora, botao

### terminal (3 versões)

**client/public/ferramentas/cacabug/js/80-terminal.js** ⭐ mais completa — 52.6 KB, 505 linhas, 52 funções
- O que faz: "========================================================================="
- Usa: 🔊 Fala (TTS), 💾 Salva no aparelho
- Fala com: cdn.jsdelivr.net
- Algumas funções: PC, $, E, espera, status, pst, carregarScript, carregarCss, prepararTela, ir, escreverTela, enviar, tamanho, ligado, conectar
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/mini-sk/js/86-terminal.js** — 28.2 KB, 411 linhas, 34 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP, 🗺 Gráficos
- Bibliotecas: Chart.js
- Fala com: cdn.jsdelivr.net, registry.npmjs.org, api.npms.io
- Algumas funções: fs, resolve, isDir, isFile, children, allUnder, base, join, print, err, printHTML, promptText, words, flags, checkpoint
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/um-por-um/js/70-terminal.js** — 14.4 KB, 50 linhas, 17 funções
- O que faz: "70-terminal */"
- Usa: 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Algumas funções: auto, tok, ligado, acharEnderecos, pintarPortas, verPorta, escrever, status, conectar, mandar, cmd, levarProjeto, desenhar, $, rodar

### terminal chat (2 versões)

**client/public/ferramentas/ai-studio/js/terminal-chat.js** ⭐ mais completa — 5.2 KB, 72 linhas, 9 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Algumas funções: $id, toast, ligadoModo, comandos, rodar, enfeitar, aplicar, trocar, botao

**client/public/ferramentas/cacabug/ferramentas/ai-studio/js/terminal-chat.js** — 5.2 KB, 72 linhas, 9 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Algumas funções: $id, toast, ligadoModo, comandos, rodar, enfeitar, aplicar, trocar, botao

### terminal pc

**client/public/ferramentas/mini-juridico/js/72-terminal-pc.js** — 23.5 KB, 268 linhas, 35 funções
- O que faz: "========================================================================="
- Usa: 📝 Word, 💾 Salva no aparelho, 📂 Abre arquivos
- Algumas funções: PC, token, lerMinhas, gravarMinhas, ligado, win, pausa, sep, status, gravar, escrever, pintarStatus, conectar, fim, garantir

### testar chave de ia

**client/public/ferramentas/mini-juridico/ferramentas/testar-ia.html** — 14.6 KB, 120 linhas, 10 funções
- O que faz: "Testar chave de IA" — telas/seções: 🔌 Testar chave de IA · Resultado — botões: ▶ Testar · 📋 Copiar o resultado (sem a chave)
- Usa: 🤖 IA, 💾 Salva no aparelho, 📲 Instalável (PWA)
- Fala com: openapi.monica.im, api.groq.com, openrouter.ai, api.perplexity.ai, api.deepseek.com, api.openai.com, corsproxy.io, generativelanguage.googleapis.com
- Algumas funções: desligar, rol, desligar, rol, $, prov, pintarProv, passo, motivo, chamar

### testar ia (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/testar-ia.html** ⭐ mais completa — 40.9 KB, 451 linhas, 35 funções
- O que faz: "Testar IA" — telas/seções: 🧪 Testar IA — botões: 💾 Salvar chave · 🗑️ Apagar chaves · ➤ Enviar · ⏹ Parar · 🧹 Limpar · ⭐ Guardar pronto
- Usa: 🤖 IA, 📄 PDF, 📝 Word, ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho, 📲 Instalável (PWA)
- Bibliotecas: pdf.js, mammoth
- Fala com: openrouter.ai, api.perplexity.ai, api.groq.com, api.openai.com, api.x.ai, api.mistral.ai, api.together.xyz, generativelanguage.googleapis.com, api.anthropic.com, cdn.jsdelivr.net, api-publica.datajud.cnj.jus.br
- Algumas funções: desligar, rol, desligar, rol, anotar, lerT, gravarT, lerO, gravarO, novoId, agora, json, erro, chaves, provedorDaChave
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/cacabug/ferramentas/testar-ia.js** — 40.2 KB, 3 linhas, 33 funções
- O que faz: "Testar IA" — telas/seções: 🧪 Testar IA — botões: 💾 Salvar chave · 🗑️ Apagar chaves · ➤ Enviar · ⏹ Parar · 🧹 Limpar · ⭐ Guardar pronto
- Usa: 🤖 IA, 📄 PDF, 📝 Word, ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho
- Bibliotecas: pdf.js, mammoth
- Fala com: openrouter.ai, api.perplexity.ai, api.groq.com, api.openai.com, api.x.ai, api.mistral.ai, api.together.xyz, generativelanguage.googleapis.com, api.anthropic.com, cdn.jsdelivr.net, api-publica.datajud.cnj.jus.br
- Algumas funções: desligar, rol, anotar, lerT, gravarT, lerO, gravarO, novoId, agora, json, erro, chaves, provedorDaChave, chave, mascarar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### testar ia html

**client/public/ferramentas/mini-juridico/js/lib/ferr/testar-ia_html.js** — 12.1 KB, 3 linhas, 6 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🤖 IA
- Fala com: openapi.monica.im, api.groq.com, openrouter.ai, api.perplexity.ai, api.deepseek.com, api.openai.com, corsproxy.io, generativelanguage.googleapis.com
- Algumas funções: $, prov, pintarProv, passo, motivo, chamar

### testar k testar código e projeto aqui dentro sem ia sem servid

**client/public/ferramentas/um-por-um/js/56-testar.js** — 11.2 KB, 57 linhas, 16 funções
- O que faz: "56-testar (24/12-K) · 👁 TESTAR código e projeto aqui dentro (sem IA, sem servid"
- Usa: 💾 Salva no aparelho
- Bibliotecas: React, Tailwind
- Fala com: cdn.jsdelivr.net
- Algumas funções: mk, av, seg, resolver, ehReact, paginaHTML, paginaReact, mk, junta, acha, req, paginaDe, abrirPainel, $, rodar

### textarea

**client/src/components/ui/textarea.tsx** — 649 B, 23 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### texto

**client/public/ferramentas/mini-juridico/js/18-texto.js** — 5.1 KB, 77 linhas, 7 funções
- O que faz: "========================================================================="
- Algumas funções: inline, mdParaHtml, cel, htmlParaTexto, limparHtml, andar, textoParaHtml

### theme provider

**client/src/components/theme-provider.tsx** — 1.1 KB, 47 linhas, 3 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 💾 Salva no aparelho
- Algumas funções: ThemeProvider, toggleTheme, useTheme

### theme toggle

**client/src/components/theme-toggle.tsx** — 470 B, 19 linhas, 1 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: ThemeToggle

### this is the internal state of the sidebar

**client/src/components/ui/sidebar.tsx** — 21.3 KB, 728 linhas, 25 funções
- O que faz: "This is the internal state of the sidebar."
- Algumas funções: useSidebar, SidebarProvider, handleKeyDown, Sidebar, SidebarTrigger, SidebarRail, SidebarInset, SidebarInput, SidebarHeader, SidebarFooter, SidebarSeparator, SidebarContent, SidebarGroup, SidebarGroupLabel, SidebarGroupAction

### titulo

**client/public/ferramentas/mini-sk/js/98k-versao-pronta.js** — 17.4 KB, 153 linhas, 19 funções
- O que faz: "' + titulo + '"
- Usa: 🗜 ZIP, 📂 Abre arquivos, 📲 Instalável (PWA)
- Algumas funções: fichas, ficha, base, peso, familias, nomeApp, indexHTML, esc, pintar, semChiclete, abrir, fechar, SW, criar, ver

### toast

**client/src/components/ui/toast.tsx** — 4.7 KB, 128 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### toaster

**client/src/components/ui/toaster.tsx** — 772 B, 34 linhas, 1 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: Toaster

### tocar e mudar laboratório visual dentro do mini sk

**client/public/ferramentas/mini-sk/js/98e-tocar-mudar.js** — 1.4 KB, 20 linhas, 1 funções
- O que faz: "🎯 Tocar e mudar (laboratório visual) dentro do Mini SK (05/12)"
- Algumas funções: abrir

### todo cliente do gemini tenta outro nome de modelo se o google tirar um do

**server/routes/ai.ts** — 44.5 KB, 862 linhas, 8 funções
- O que faz: "15/11: todo cliente do Gemini tenta outro nome de modelo se o Google tirar um do"
- Usa: 🤖 IA
- Fala com: api.openai.com, api.perplexity.ai, api.groq.com
- Algumas funções: sanitizeKey, autoDetectProvider, truncateChatHistory, geminiStreamWithKey, geminiStreamMessagesWithKey, openAiCompatStream, getGeminiCredentials, getUserGeminiKey
- 🚨 Tem marca da Replit (pode parar fora de lá).

### toggle

**client/src/components/ui/toggle.tsx** — 1.5 KB, 44 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### toggle group

**client/src/components/ui/toggle-group.tsx** — 1.7 KB, 62 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### token generator

**client/src/pages/token-generator.tsx** — 17.8 KB, 450 linhas, 4 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 💾 Salva no aparelho
- Algumas funções: TokenGenerator, formatCpf, generateToken, copyToClipboard

### token pdpj html

**client/public/ferramentas/mini-juridico/js/lib/ferr/token-pdpj_html.js** — 18.1 KB, 3 linhas, 19 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho
- Fala com: gateway.stg.cloud.pje.jus.br, domicilio-eletronico.pdpj.jus.br, gateway.cloud.pje.jus.br
- Algumas funções: $, ler, gravar, st, noPC, formatarPem, derLen, der, pkcs1para8, bytesDaChave, hasAlgOid, b64u, txt64, chave, gerarToken
- 🚨 Tem marca da Replit (pode parar fora de lá).

### tooltip

**client/src/components/ui/tooltip.tsx** — 1.2 KB, 33 linhas, 0 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)

### transcrever áudio

**client/public/ferramentas/mini-juridico/ferramentas/transcrever.html** — 20.6 KB, 197 linhas, 22 funções
- O que faz: "Transcrever Áudio" — telas/seções: 🎙 Transcrever Áudio · ' + (i + 1) + '. ' + E(it.nome) + ' · ÁUDIO ' + (i + 1) + ' — ' + E(it.nome) + ' · TRANSCRIÇÃO DE ÁUDIOS — botões: 🎙 Transcrever todos · ⬇ Baixar em Word · 📋 Copiar tudo · ⬇ .txt · 🎙 Transcrever este · ✕ Tirar da lista
- Usa: 🤖 IA, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Fala com: api.groq.com, generativelanguage.googleapis.com
- Algumas funções: desligar, rol, desligar, rol, $, E, chavesDoApp, lerLocal, gravarLocal, chave, pintarChave, tamanho, relogio, sha256, duracao

### transcrever html

**client/public/ferramentas/mini-juridico/js/lib/ferr/transcrever_html.js** — 18.2 KB, 3 linhas, 18 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🤖 IA, 💾 Salva no aparelho, 📂 Abre arquivos
- Fala com: api.groq.com, generativelanguage.googleapis.com
- Algumas funções: $, E, chavesDoApp, lerLocal, gravarLocal, chave, pintarChave, tamanho, relogio, sha256, duracao, tipoDe, pintar, transcrever, groq

### triagem de código

**client/public/ferramentas/cacabug/ferramentas/triagem.js** — 108.6 KB, 3 linhas, 127 funções
- O que faz: "Triagem de Código"
- Usa: 📄 PDF, 🗜 ZIP, 🔎 OCR, 💾 Salva no aparelho, 🗺 Gráficos
- Bibliotecas: pdf.js, JSZip, Tesseract, marked, Chart.js, React, Vue, Bootstrap, highlight.js
- Algumas funções: renderLista, abrirConversa, conversaAtiva, renderMensagens, enviarMensagem, formatarHora, salvar, renderLista, renderMensagens, enviarMensagem, enviarMensagem, formatarHora, renderLista, renderMensagens, enviarMensagem

### trocar cor escuro padrão ou claro fica guardado neste aparelho

**client/public/ferramentas/mini-juridico/js/02-tema.js** — 1.2 KB, 17 linhas, 3 funções
- O que faz: "15/12: 🌙/☀️ TROCAR COR — escuro (padrão) ou claro. Fica guardado neste aparelho"
- Usa: 💾 Salva no aparelho
- Algumas funções: pintar, trocar, ligar

### tsx

**client/public/ferramentas/mini-sk/js/61-tsx.js** — 8.7 KB, 133 linhas, 8 funções
- O que faz: "========================================================================="
- Bibliotecas: Tailwind
- Fala com: cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com
- Algumas funções: fs, carregarBabel, acharArquivo, tentar, deFora, montar, urlDe, mostrarErro

### tsx para html

**client/public/ferramentas/cacabug/ferramentas/tsx-para-html.js** — 27.6 KB, 3 linhas, 20 funções
- O que faz: "TSX para HTML" — telas/seções: ⚛️ TSX → HTML (teste) · Qual tela abrir primeiro? · 📖 Mapa do manual — ' + esc(d.entrada) + ' · 🧭 Telas (ordem do manual) · 🔌 Rotas do servidor (API) — o que cada uma faz — botões: 📂 Escolher arquivos ou o .zip · ⚙️ Converter · ▶ Ver como fica · ⬇ Baixar o .html · 📖 Baixar o manual organizado (.html)
- Usa: 🗜 ZIP
- Bibliotecas: JSZip, Tailwind
- Fala com: cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com
- Algumas funções: $, esc, norm, achar, resolver, ehPacote, pacoteDe, carregarBabel, b64, visita, useSk, createRoot, fazerMapa, usadas, montar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### types

**client/src/pages/filtrador.tsx** — 38.2 KB, 736 linhas, 25 funções
- O que faz: "── Types ──────────────────────────────────────────────────────────────────────"
- Usa: 📝 Word, 🔎 OCR, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: pdf.js, Tesseract, mammoth
- Fala com: unpkg.com
- Algumas funções: saveLS, loadLS, cleanMarkdownNoise, splitParagraphs, normalizeForCompare, makeShingles, signature, jaccard, parseLines, buildRegexList, applyBanRules, applyCaptureRules, filterText, escapeHtml, download

### u esc cv titulo

**client/public/ferramentas/um-por-um/js/40-ia.js** — 52.7 KB, 338 linhas, 59 funções
- O que faz: "'+U.esc(cv.titulo)+'"
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 💾 Salva no aparelho, 📂 Abre arquivos, 📷 Câmera
- Fala com: api.groq.com, generativelanguage.googleapis.com, openrouter.ai, api.deepseek.com, api.anthropic.com, api.openai.com, openapi.monica.im
- Algumas funções: detectarProv, cfg, salvarCfg, tkn, medirPedido, anotarUso, pintarMedidor, abrirMedidor, chamar, revezar, trocavel, perguntar, perguntarUm, ultU, listarModelos
- 🚨 Tem marca da Replit (pode parar fora de lá).

### usa a mesma lista do jurídico inteiro reconhece sk ant do claude aq d

**client/src/pages/codigo.tsx** — 43.2 KB, 1018 linhas, 16 funções
- O que faz: "15/11: usa a mesma lista do jurídico inteiro (reconhece sk-ant- do Claude, AQ. d"
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 💾 Salva no aparelho, 📂 Abre arquivos
- Fala com: api.groq.com
- Algumas funções: detectProvider, CodeBlock, doCopy, RenderText, RenderContent, CodeAssistant, applyKey, saveCurrentKey, loadKey, removeKey, stopGeneration, clearHistory, exportConversation, handleImport, copyMessage
- 🚨 Tem marca da Replit (pode parar fora de lá).

### use mobile

**client/src/hooks/use-mobile.tsx** — 565 B, 20 linhas, 2 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: useIsMobile, onChange

### utils

**client/src/lib/utils.ts** — 166 B, 7 linhas, 1 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: cn

### validador de código testador de api (2 versões)

**client/public/ferramentas/laboratorio-sk/ferramentas/validador-api.html** ⭐ mais completa — 26.6 KB, 935 linhas, 12 funções
- O que faz: "Validador de Código + Testador de API" — telas/seções: 🧪 Validador de Código + Testador de API · Testar API · ✅ Validação de Código · 🔌 APIs Detectadas · 📋 Lista de APIs — botões: Selecionar ZIP · ✕ · ✅ Validação · 🔌 APIs Detectadas · 🧪 Testar APIs · 🧪 Testar · 🚀 Executar Teste
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: api.exemplo.com
- Algumas funções: desligar, rol, handleFile, validateCode, detectAPIs, displayResults, switchTab, openApiTest, testAPI, analyzeResponse, closeApiModal, escapeHtml
- 🚨 Tem marca da Replit (pode parar fora de lá).
- 📎 Depende de arquivos .js separados (precisa deles junto).

**client/public/ferramentas/cacabug/ferramentas/validador-api.js** — 26.6 KB, 3 linhas, 10 funções
- O que faz: "Validador de Código + Testador de API" — telas/seções: 🧪 Validador de Código + Testador de API · Testar API · ✅ Validação de Código · 🔌 APIs Detectadas · 📋 Lista de APIs — botões: Selecionar ZIP · ✕ · ✅ Validação · 🔌 APIs Detectadas · 🧪 Testar APIs · \n 🧪 Testar\n · 🚀 Executar Teste
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Fala com: api.exemplo.com
- Algumas funções: handleFile, validateCode, detectAPIs, displayResults, switchTab, openApiTest, testAPI, analyzeResponse, closeApiModal, escapeHtml
- 🚨 Tem marca da Replit (pode parar fora de lá).

### variants based on alignment

**client/src/components/ui/input-group.tsx** — 4.9 KB, 169 linhas, 6 funções
- O que faz: "Variants based on alignment."
- Algumas funções: InputGroup, InputGroupAddon, InputGroupButton, InputGroupText, InputGroupInput, InputGroupTextarea

### ver arquivo

**client/public/ferramentas/meu-chat/js/86-ver-arquivo.js** — 5.4 KB, 53 linhas, 5 funções
- O que faz: "========================================================================="
- Algumas funções: $, pCaixa, ver, fechar, gravar

### verificador de citações

**client/public/ferramentas/verificador-citacoes.html** — 24.6 KB, 258 linhas, 20 funções
- O que faz: "Verificador de Citações" — telas/seções: 1) O texto · 📋 Regra para colar nas instruções da IA · 2) Resultado · 3) Cada citação · 4) O texto marcado — botões: 🔎 Verificar · 📂 Abrir arquivo (.txt, .docx, .pdf) · Limpar · 📋 Copiar a regra · 📝 Baixar o relatório em Word · 📋 Copiar o relatório
- Usa: 📄 PDF, 📝 Word, 🗜 ZIP, ⚖️ DJEN/CNJ/tribunal, 🌐 Pesquisa na internet, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: pdf.js, JSZip
- Fala com: www.planalto.gov.br, scon.stj.jus.br, jurisprudencia.stf.jus.br, duckduckgo.com, www.jusbrasil.com.br, cdnjs.cloudflare.com
- Algumas funções: desligar, rol, desligar, rol, $, esc, linksPara, numeroEstranho, cnjConfere, verificar, add, temLinkPerto, pintar, n, aviso

### virar app pwa instalável (2 versões)

**client/public/ferramentas/virar-app.html** ⭐ mais completa — 108.8 KB, 149 linhas, 106 funções
- O que faz: "Virar App (PWA instalável)" — botões: ☁️ Publicar e me dar o link · ⬇ Baixar o pacote do app (.zip)
- Usa: 🗜 ZIP, 🐙 GitHub, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, api.github.com
- Algumas funções: desligar, rol, s, u, o, h, A, n, s, n, f, s, n, s, h

**client/public/ferramentas/cacabug/ferramentas/virar-app.js** — 109.2 KB, 3 linhas, 104 funções
- O que faz: "Virar App (PWA instalável)" — botões: ☁️ Publicar e me dar o link · ⬇ Baixar o pacote do app (.zip)
- Usa: 🗜 ZIP, 🐙 GitHub, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, api.github.com
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

### visualizador de markdown

**client/public/ferramentas/cacabug/ferramentas/markdown.js** — 30.4 KB, 3 linhas, 24 funções
- O que faz: "Visualizador de Markdown" — telas/seções: Visualizador de Markdown · '+escapeHTML(currentFileName||'Documento')+' — botões: 📑 · 🔍 · \n 📂 Abrir \n · \n 💾 Exportar \n · ✕ · 📋 Copiar código · 📋 Seção · 📝 MD · 📋 · 📋 Copiar
- Usa: 📂 Abre arquivos
- Bibliotecas: marked, highlight.js
- Fala com: cdn.jsdelivr.net
- Algumas funções: loadFile, readFile, render, buildTOC, bindCodeCopies, copySection, copySectionMD, extractText, extractMarkdownSection, exportHTML, toggleSearch, clearSearch, doSearch, walkAndHighlight, searchKey

### voz (2 versões)

**client/public/ferramentas/mini-juridico/js/12-voz.js** ⭐ mais completa — 15.7 KB, 228 linhas, 22 funções
- O que faz: "========================================================================="
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 📂 Abre arquivos, 📷 Câmera
- Fala com: generativelanguage.googleapis.com, api.groq.com
- Algumas funções: noPC, cfg, audioFrancisco, francisco, limpar, pedacos, wav, w, audioGemini, parar, vozesNaturais, nat, falar, fim, usarGravador

**client/public/ferramentas/mini-sk/js/83-voz.js** — 9.5 KB, 166 linhas, 17 funções
- O que faz: "========================================================================="
- Usa: 🔊 Fala (TTS), 🎤 Ditado
- Algumas funções: salvar, carregarVozes, melhorVoz, limpar, pedacos, falar, parar, estado, ouvir, norm, ehEco, enviarFala, ligar, desligar, ajustesHTML

### voz conversa

**client/public/ferramentas/mini-juridico/js/42-voz-conversa.js** — 20.1 KB, 218 linhas, 24 funções
- O que faz: "========================================================================="
- Algumas funções: ACOES_MOTOR, regrasAcoes, cfgConv, salvarCfg, $, contexto, sistema, abrir, pintarVozes, mostrarVoz, mini, fechar, mudar, bolha, tocou

### voz kit o servidorzinho de voz francisco voz francisco py em base64 grav

**client/public/ferramentas/um-por-um/js/41-voz-kit.js** — 6.3 KB, 3 linhas, 0 funções
- O que faz: "41-voz-kit — o servidorzinho de voz Francisco (voz-francisco.py) em base64, grav"

### zip (2 versões)

**client/public/ferramentas/mini-sk/js/20-zip.js** ⭐ mais completa — 13.4 KB, 219 linhas, 14 funções
- O que faz: "========================================================================="
- Usa: 📝 Word, 🗜 ZIP
- Algumas funções: CRC_TABLE, crc32, streamThrough, read, write, tipoPorBytes, b, tarCabecalhoOk, ehCompactado, nomeSemExt, formatoNaoAbre, lerTar, str, readAny
- 🚨 Tem marca da Replit (pode parar fora de lá).

**client/public/ferramentas/cacabug/js/20-zip.js** — 6.6 KB, 120 linhas, 5 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP
- Algumas funções: CRC_TABLE, crc32, streamThrough, read, write
