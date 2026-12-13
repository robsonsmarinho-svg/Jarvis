# J.A.R.V.I.S.

Assistente de voz pessoal do Robson, publicado em https://robsonsmarinho-svg.github.io/Jarvis/

## Como usar
1. Abra o ⚙ e cole a chave do Gemini (Google AI Studio). Ela fica só no aparelho.
2. Toque em **FALAR** (ou no rosto) e converse. Ele continua ouvindo até você tocar em **ENCERRAR**.
3. Se algo falhar: ⚙ → **Copiar diagnóstico**.

## Como funciona
- **Ao vivo** (padrão): voz para voz em tempo real pela Gemini Live API, com interrupção falando por cima.
- **Clássico** (reserva automática): reconhecimento de voz do Chrome → Gemini em streaming → fala frase a frase (voz do aparelho ou voz neural do Gemini).
- **Avatar**: quadros do avatar do dono trocados conforme o volume da voz, com efeito holográfico 3D. O avatar do dono fica criptografado em `avatar.enc` e só abre com o link pessoal; também é possível carregar GIFs ou fotos pelo ⚙ (ficam só no aparelho).
- `legacy.html`: versão antiga (GPT, Claude, Duelo, anexos).
