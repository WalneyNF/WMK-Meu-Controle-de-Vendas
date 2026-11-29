# WMK Meu Controle de Vendas — v2.0.0

PWA pessoal, sem servidor e sem dependências externas. Registro de vendas, metas, conferência de caixa e histórico de alterações. Licença MIT. Autor: Walney Moreira Klein — walneyk@hotmail.com.

## Publicação
1. Crie o repositório `WMK-Meu-Controle-de-Vendas` no GitHub.
2. Extraia o ZIP e envie os arquivos para a raiz da branch `main`.
3. Settings > Pages > Deploy from a branch > main > / (root) > Save.
4. Abra a URL HTTPS indicada pelo GitHub Pages. No iPhone, Safari > Compartilhar > Adicionar à Tela de Início. No Android, Chrome > menu > Instalar aplicativo.
5. Instale antes de registrar vendas; use sempre o mesmo ícone e endereço. Navegador e PWA podem ter armazenamentos distintos.

## Segurança dos registros
A versão 2 mantém cópias em IndexedDB e localStorage, com revisão para selecionar a cópia mais recente, versão anterior e snapshots diários internos no IndexedDB. A versão 1 é lida automaticamente na mesma origem e perfil. A importação mescla por ID e mantém o registro local em conflitos, guardando a versão importada conflitante no histórico. Não use várias abas simultaneamente. As duas cópias locais podem desaparecer juntas caso o iOS limpe dados do site; não são backups externos.

Ao final de cada expediente: abra Backup e relatórios > Compartilhar backup / salvar em Arquivos > Salvar em Arquivos > iCloud Drive (se habilitado) ou envie a pessoa de confiança. Confira o arquivo fora do aplicativo e marque Confirmar cópia externa guardada. Guarde versões de dias diferentes. A confirmação é manual; não há sincronização automática com iCloud nem servidor remoto. CSV é um relatório do período filtrado, não um backup completo. Para recuperar em outro telefone, use Importar backup e selecione o JSON. Nunca coloque backups no repositório público. Não inclua dados pessoais de clientes. Use bloqueio de tela. Os registros são editáveis e não constituem prova independente.

## Teste local
Execute `python -m http.server 8000` e abra `http://localhost:8000`. Teste venda fictícia, fechar/reabrir, modo offline após carregar, exportação, restauração e importação duplicada antes de uso real. Service workers exigem HTTPS ou localhost. Não apague dados reais para testar.

A sincronização remota exigirá um backend autenticado (por exemplo Supabase), regras de acesso e configuração do proprietário. Não há credenciais ou serviço de nuvem incorporados nesta versão.
