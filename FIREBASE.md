# ZACMOTION — Firebase Auth (Google) + Firestore

Login **somente com Google**. A pessoa fica memorizada: nome, foto, plano,
favoritos, histórico de prompts copiados (Gemini/Claude) e contagem.

## Como ligar (5 minutos, uma vez)

1. Crie um projeto em https://console.firebase.google.com
2. **Authentication → Sign-in method → Google → Ativar.**
3. **Firestore Database → Criar banco** (modo produção).
4. **Firestore → Regras**: cole o conteúdo de `firestore.rules` e publique.
5. **Configurações do projeto → Seus apps → Web (`</>`)**: registre o app
   e copie o objeto `firebaseConfig`.
6. Cole os valores em `firebase-config.js` (substituindo os `COLE_AQUI`).
7. **Authentication → Settings → Authorized domains**: adicione o domínio
   onde o site vai morar (ex.: `zacode-tech.github.io`).

Pronto: o botão "Continuar com Google" passa a abrir o popup real do
Firebase Auth, e cada login cria/atualiza `users/{uid}` no Firestore.
Favoritar, copiar prompt, trocar nome e assinar plano sincronizam sozinhos
(debounce de 600ms, `merge: true`). Ao voltar em outro aparelho com a
mesma conta Google, favoritos/histórico/plano são restaurados e mesclados
com o que houver neste navegador.

## Sem config (vitrine local)

Enquanto `firebase-config.js` estiver com `COLE_AQUI`, nada quebra: a conta
fica memorizada neste navegador (`localStorage`), igual à prévia aprovada.
O modal de login avisa isso com honestidade.

## Segurança

- Nenhuma senha é pedida ou guardada; o provedor é só o Google.
- Regras do Firestore: cada `uid` só acessa o próprio documento.
- A `apiKey` web do Firebase é pública por design; quem protege os dados
  são as regras + domínios autorizados.
