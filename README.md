# Calculadora de Bônus — Deploy no Netlify

## Estrutura do projeto

```
bonus-calc/
├── index.html                  # App principal
├── netlify.toml                # Configuração do Netlify
├── netlify/
│   └── functions/
│       └── calculate.js        # Backend seguro (chave da API fica aqui)
└── README.md
```

## Passo a passo para publicar

### 1. Criar conta no Netlify
Acesse https://netlify.com e crie uma conta gratuita.

### 2. Subir os arquivos

**Opção A — Pelo site (mais fácil):**
1. Acesse https://app.netlify.com
2. Clique em "Add new site" → "Deploy manually"
3. Arraste a pasta `bonus-calc` inteira para a área indicada
4. Aguarde o deploy (menos de 1 minuto)

**Opção B — Via GitHub (recomendado para atualizações):**
1. Crie um repositório no GitHub e suba os arquivos
2. No Netlify: "Add new site" → "Import from Git"
3. Conecte o repositório
4. Build settings: deixe em branco (não precisa de build)

### 3. Configurar as variáveis de ambiente (OBRIGATÓRIO)

No painel do Netlify:
1. Vá em **Site configuration** → **Environment variables**
2. Adicione as duas variáveis abaixo:

| Variável | Valor |
|----------|-------|
| `ANTHROPIC_API_KEY` | Sua chave da API da Anthropic (começa com `sk-ant-...`) |
| `APP_PASSWORD` | A senha que sua equipe vai usar para acessar o app |

> ⚠️ Nunca compartilhe ou publique a `ANTHROPIC_API_KEY`.

### 4. Pronto!
Após salvar as variáveis, o Netlify vai redeployar automaticamente.
Compartilhe o link gerado (ex: `seu-app.netlify.app`) com sua equipe.

## Como usar o app
1. Acesse o link e insira a senha configurada
2. Selecione o nível VIP do jogador
3. Faça upload da Screenshot 1 (30 dias) e Screenshot 2 (90 dias)
4. Clique em "Calcular bônus"

## Onde obter a chave da API
Acesse https://console.anthropic.com → API Keys → Create Key
