# OfficinaMentis App

Plataforma clínica multiusuário integrada ao Firebase Auth e Cloud Firestore (`officinamentisapp`), com link direto de confirmação de presença 24h via WhatsApp.

## 1. Atualização no GitHub Pages
Substitua o arquivo `index.html` na raiz da branch `main` (Add file → Upload files → Commit changes).

## 2. Regra do Firestore para o Link de Confirmação Online
No **Firebase Console → Firestore Database → Rules**, adicione o bloco `public_confirmations` (também disponível no botão **Firebase Cloud** dentro do app):

```
match /public_confirmations/{confirmId} {
  allow create, update: if request.resource.data.keys().hasOnly(['uid', 'appId', 'status', 'reason', 'respondedAt'])
    && request.resource.data.status in ['Confirmado', 'Ausência Justificada'];
  allow read, delete: if request.auth != null && resource.data.uid == request.auth.uid;
}
```
