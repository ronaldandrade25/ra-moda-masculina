# Regras do Firestore — RA Moda Masculina

Copie o bloco abaixo e cole no Console do Firebase:

**Firestore Database → Regras** → apague o conteúdo atual → cole isto → **Publicar**.

> **Troque `SEU-EMAIL@exemplo.com`** pelo mesmo e-mail que você cadastrar em **Authentication → Users**.
> Para mais de um admin, adicione na lista: `['admin1@x.com', 'admin2@x.com']`.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // E-mails autorizados a administrar (devem existir em Authentication → Users)
    function isAdmin() {
      return request.auth != null
        && request.auth.token.email.lower() in ['SEU-EMAIL@exemplo.com'];
    }

    match /produtos/{doc} {
      allow read: if true;
      allow write: if isAdmin();
    }

    match /categorias/{doc} {
      allow read: if true;
      allow write: if isAdmin();
    }

    match /cupons/{doc} {
      allow read: if true;
      allow write: if isAdmin();
    }

    match /configuracoes/{doc} {
      allow read: if true;
      allow write: if isAdmin();
    }

    match /vendas/{doc} {
      allow read, write: if isAdmin();
    }
  }
}
```

## O que essas regras fazem

- **produtos, categorias, cupons, configuracoes**: qualquer visitante da loja pode *ler* (necessário para o site funcionar sem login), mas só o(s) e-mail(s) listados em `isAdmin()` podem *escrever* (criar, editar, excluir).
- **vendas**: dado sensível (faturamento) — só o(s) e-mail(s) autorizado(s) podem ler ou escrever.
- Mesmo que outra pessoa consiga criar uma conta no seu Authentication, ela **não** terá acesso se o e-mail dela não estiver na lista.

## Como liberar o acesso ao login

1. Ative **Authentication → Sign-in method → E-mail/senha**.
2. Cadastre o usuário em **Authentication → Users → Adicionar usuário** (e-mail + senha).
3. Coloque **esse mesmo e-mail** em `isAdmin()` nas regras (em minúsculas) e clique em **Publicar**.
4. Entre em `admin.html` com esse e-mail e senha — pronto.

Sem isso, as escritas ficam bloqueadas.
