# Luiz RM Tattoo

Site do tatuador Luiz RM (pontilhismo e geometria) — Florianópolis.

## Publicar no GitHub Pages
Settings → Pages → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save.
O site fica em `https://marcuscastelotattoo.github.io/luiz-rm/`.

## Configuração (em `index.html`, objeto `site`)
- `whatsappBase`: WhatsApp que recebe os pedidos (`https://wa.me/5548996290617`).
- `mensagemWhatsApp`: mensagem inicial ("Olá, Luiz! Vim pelo seu site e quero agendar a minha tatuagem.").
- `webhookUrl`: link do webhook (Make, Zapier, n8n…). Vazio = não envia.
  Cada envio chega com os campos separados: `data`, `hora`, `nome`, `telefone`, `whatsapp`,
  `quando_tatuar`, `ideia_tatuagem`, `idioma`, `origem` (data e hora no horário de Brasília).
- `googleAvaliar`: link direto para avaliar o Luiz no Google (Perfil da Empresa → "Pedir avaliações"). Vazio = abre a busca do Google.
- `estilos`, `portfolio`, `avaliacoes`: fotos e textos (imagens em `assets/`, com versões `-480` e `-360`).
