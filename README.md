# Precificação para Assistência Técnica

App de precificação para assistência técnica de celular (uso pessoal). Roda inteiro no navegador, sem servidor. Os dados ficam salvos no próprio aparelho.

## Publicar no GitHub Pages
1. No GitHub, crie um repositório novo (ex.: `precificacao`).
2. Envie todos os arquivos desta pasta para a raiz do repositório (Add file > Upload files).
3. Vá em Settings > Pages. Em "Build and deployment", escolha "Deploy from a branch", branch `main`, pasta `/ (root)`, e salve.
4. Aguarde 1 a 2 minutos. O endereço será `https://SEU-USUARIO.github.io/precificacao/`.

## Instalar no celular
- iPhone (Safari): Compartilhar > Adicionar à Tela de Início.
- Android (Chrome): menu ⋮ > Instalar app (ou Adicionar à tela inicial).

## Seus dados
- Ficam no navegador de cada aparelho (localStorage). Não sincronizam entre aparelhos.
- Em Ajustes > Backup dos dados, gere o código, copie e restaure em outro aparelho.
- No iPhone, o ícone instalado tem armazenamento separado do Safari: restaure o backup dentro do ícone.
- Limpar o histórico do navegador apaga os dados. Faça backup de vez em quando.

## Atualizar o app
Substitua o `index.html` no repositório. Para o celular pegar a versão nova, abra o app com internet e feche e abra de novo. Se não atualizar, aumente o número de `V` em `sw.js` (ex.: `prec-v2`).
