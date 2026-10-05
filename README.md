# app-vitrine

App de referência da vitrine, conectado à **API da turma** (`https://api.mockmerce.com.br/v1`).

Ele existe para dois usos:

1. **Demonstração em aula** — projetar o comportamento correto de cada tela
2. **Piso do Checkpoint** — tudo que ele faz, o app do grupo precisa fazer

> ### O piso, não o teto
>
> Os grupos reproduzem as **decisões de engenharia** deste app: a arquitetura
> em camadas, o padrão de hooks, o tratamento de erro, a separação entre
> armazenamento seguro e comum.
>
> As **decisões de produto** são deles: tema, nome, marca, telas e textos.
> Trocar as cores em `src/lib/tema.ts` não transforma este app no app do grupo.

---

## Como rodar

```bash
npm install
cp .env.example .env   # cole a API key do seu grupo
npx expo start
```

```bash
npm run typecheck
```

> **Não roda na web.** O SecureStore não existe no navegador (não há Keychain
> no browser). Use celular ou emulador.

### O `.env`

| Variável | O que é |
|---|---|
| `EXPO_PUBLIC_API_URL` | Base da API, **com o `/v1`** |
| `EXPO_PUBLIC_API_KEY` | Chave da loja do grupo (`sk_live_...`), gerada no painel do aluno |
| `EXPO_PUBLIC_STUDENT_RM` | Seu RM — é por ele que o professor vê quem trabalhou |

Sem a `EXPO_PUBLIC_API_KEY`, **toda** requisição volta `401` — inclusive o
login, o que faz o erro parecer senha errada. A tela de login avisa quando a
chave está vazia.

Depois de editar o `.env`, reinicie com `npx expo start --clear`. O Expo
injeta as variáveis em tempo de build; sem limpar o cache, o valor antigo
continua no bundle.

---

## As duas identidades

A parte que mais confunde no começo: cada requisição carrega **dois** tipos de
identidade, e elas respondem a perguntas diferentes.

| Header | Responde | Vem de | Quando vai |
|---|---|---|---|
| `X-API-Key` | *Qual loja é?* | `.env` (igual para o grupo) | **Sempre**, inclusive no login |
| `X-Student-RM` | *Quem do grupo desenvolveu?* | `.env` | Sempre |
| `Authorization: Bearer` | *Quem está logado?* | SecureStore (individual) | Só depois do login |

Os três são injetados pelo interceptor em `src/api/client.ts`. Nenhum service
e nenhuma tela monta header na mão.

---

## Inventário — o que o app faz e onde está

### Autenticação e sessão

| Requisito | Onde |
|---|---|
| Login contra `POST /auth/login` | `src/services/authService.ts` |
| Token em SecureStore (criptografado pelo SO) | `src/storage/armazenamentoSeguro.ts` |
| Dados do usuário em AsyncStorage (perfil offline) | `src/storage/armazenamentoLocal.ts` |
| Sessão persiste ao fechar e reabrir | `AuthContext` → `restaurarSessao` |
| Logout apaga credencial, dados e cache | `AuthContext` → `limparSessao` |
| Rotas protegidas com **três** caminhos, sem flash | `src/navigation/RootNavigator.tsx` |
| `401` em qualquer requisição derruba a sessão | `src/api/client.ts` + `src/storage/sessaoExpirada.ts` |

### Catálogo

| Requisito | Onde |
|---|---|
| Listagem com pull-to-refresh | `ListaProdutosScreen` → `refreshing` / `onRefresh` |
| Detalhe com **id na chave de cache** | `src/hooks/useProdutos.ts` → `useProduto` |
| Busca com debounce de 400ms | `useDebounce` + `useBuscaProdutos` |
| Quatro estados de UI | `ListaProdutosScreen` → `conteudo()` |
| Erros em português com "tentar novamente" | `client.ts` → `traduzirErro` + `EstadoErro` |

### Coleção pessoal

| Requisito | Onde |
|---|---|
| Salvar/remover na listagem e no detalhe | `BotaoFavorito` em `CardProduto` e `DetalheProdutoScreen` |
| Tela dedicada | `FavoritosScreen` |
| Separada por usuário (chave inclui o id) | `CHAVES.favoritos(usuarioId)` |
| Sobrevive ao fechar o app, funciona em modo avião | `FavoritosContext` + AsyncStorage |

### Perfil

| Requisito | Onde |
|---|---|
| Foto (ou iniciais), nome e e-mail | `PerfilScreen` + `components/Avatar.tsx` |
| Contagem de itens salvos | `PerfilScreen` ← `useFavoritos()` |
| Estado das notificações + token do aparelho | `components/CartaoNotificacoes.tsx` |
| Botão de sair | `PerfilScreen` → `sair()` |

### Notificações push (FCM)

> **Não funciona no Expo Go.** Push remoto saiu do Expo Go no SDK 53 — é
> preciso um development build, e um `google-services.json` na raiz do
> projeto. Passo a passo em `semana-06-notificacoes/PASSO-A-PASSO-FIREBASE.md`.

| Requisito | Onde |
|---|---|
| Handler (o que aparece com o app **aberto**) | `src/lib/notificacoes.ts` |
| Canal do Android (obrigatório desde o Android 8) | `src/lib/notificacoes.ts` → `prepararCanalAndroid` |
| Permissão com os três desfechos + `indisponivel` | `NotificacoesContext` → `preparar` |
| Token **nativo** do FCM (`getDevicePushTokenAsync`) | `NotificacoesContext` → `preparar` |
| Registro do aparelho a cada abertura | `services/notificacoesService.ts` → `registrarAparelho` |
| Remoção no logout, **antes** de apagar a sessão | `AuthContext` → `sair` |
| Dois listeners: chegou × tocou | `NotificacoesContext` → efeito de entrega |
| App **fechado**: o toque que abriu o app | `getLastNotificationResponseAsync` |
| Deep link `data.produtoId` → tela do produto | `NotificacoesContext` → `abrirDaNotificacao` |
| Navegar de fora da árvore de componentes | `src/navigation/navegacao.ts` |

---

## Arquitetura em camadas

```
Tela  ->  Hook  ->  Service  ->  client.ts  ->  API
```

**Nenhuma tela importa `axios`. Nenhuma tela importa `SecureStore`.**
Se você precisou importar um dos dois numa tela, a camada certa está faltando.

```
src/
  api/         client.ts — a ÚNICA instância de Axios do app
  config/      leitura do .env, com aviso quando falta a chave
  errors/      AppError: o erro que a tela sabe mostrar
  types/       o contrato da API, escrito em TypeScript
  storage/     SecureStore (credencial) vs AsyncStorage (dado)
  services/    "o que o app quer" -> "qual endpoint chamar"
  hooks/       estado de servidor (TanStack Query) + debounce
  contexts/    sessão e coleção pessoal
  navigation/  a guarda de rotas
  components/  peças burras, reaproveitadas
  screens/     as cinco telas
  lib/         queryClient, tema, formatação, conversão detalhe->resumo
```

---

## Três decisões que valem a discussão

**1. Dois tipos de produto, e não um.**
`GET /products` devolve um resumo; `GET /products/:id` devolve o detalhe. Um
tipo só, com tudo opcional, faria o TypeScript parar de ajudar justamente onde
mais ajudaria. Ver `src/types/produto.ts` e a conversão em `src/lib/produto.ts`.

**2. Favoritos são um _contexto_, e não um hook solto.**
Com `useState` por tela, cada tela teria a sua cópia: favoritar no detalhe não
apagaria a estrela da listagem que ficou montada atrás. O dado certo no disco e
errado na tela — e fechar o app "conserta". Ver o comentário no topo de
`src/contexts/FavoritosContext.tsx`.

**3. Favoritos guardam o produto inteiro, não só o id.**
Ocupa mais espaço e o preço pode envelhecer. Guardar só ids exigiria buscar na
API ao abrir a tela — e aí os favoritos parariam de funcionar offline, que é o
ponto. Não há resposta certa; há trade-off.

---

## Testes obrigatórios

Estes quatro não passam por acidente. Se algum falhar, falta uma peça.

1. **Sessão persiste.** Entre, feche o app **pelo gerenciador de aplicativos**
   (voltar para a tela inicial do celular não encerra o processo), reabra.
   Tem que cair direto na vitrine, **sem piscar o login**.

2. **Favoritos offline.** Salve dois produtos, ative o modo avião, feche e
   reabra. A tela de salvos e o perfil abrem normalmente.

3. **Favoritos por usuário.** Entre com o cliente A, salve um produto, saia,
   entre com o cliente B. A lista de B está vazia. Volte para A: o item está lá.

4. **`401` derruba a sessão.** Revogue a API key no painel (ou espere o token
   expirar) e puxe a listagem. O app volta para o login sozinho, de qualquer
   tela.
