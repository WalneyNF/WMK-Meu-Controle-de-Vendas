<div align="center">

<img src="logo.svg" width="144" alt="Logotipo WMK Meu Controle de Vendas">

# WMK Meu Controle de Vendas

**Seu registro pessoal de vendas, metas e conferência de caixa.**

[**ABRIR APLICATIVO — GitHub Pages**](https://walneynf.github.io/WMK-Meu-Controle-de-Vendas/)

PWA • iPhone • Android • Offline • MIT

</div>

## Sobre o projeto

Aplicativo gratuito de controle pessoal de vendas, sem cadastro ou servidor de dados. Registre valor, descrição, data, horário, observações e situação da conferência no caixa. Consulte totais diários e mensais, acompanhe metas e exporte relatórios.

## Acesso direto

Abra https://walneynf.github.io/WMK-Meu-Controle-de-Vendas/ no navegador. Não precisa de conta no GitHub. Se recebeu o link pelo WhatsApp, abra-o no Safari (iPhone) ou Chrome (Android), em vez do navegador interno do WhatsApp.

## Instalação no iPhone (iOS)

1. Abra o Safari e acesse o endereço acima.
2. Toque no ícone Compartilhar (quadrado com seta para cima). Se não estiver visível, toque no menu de três pontos (…) e escolha Compartilhar. Caso a barra esteja oculta, role a página para exibi-la.
3. Role o menu e toque em **Adicionar à Tela de Início**.
4. Se a opção **Abrir como app da web** aparecer, mantenha-a ativada.
5. Confirme em **Adicionar**.
6. Localize o ícone na tela inicial e abra por ele.

[Ajuda oficial do Safari](https://support.apple.com/pt-br/guide/iphone/iph42ab2f3a7/ios)

## Instalação no Android

1. Abra o Google Chrome e acesse o endereço do aplicativo.
2. Toque no menu ⋮ próximo à barra de endereço.
3. Selecione **Instalar e criar atalho > Instalar**, **Instalar aplicativo** ou **Adicionar à tela inicial**, conforme a versão do Chrome.
4. Confirme as instruções e abra pelo ícone criado.

[Ajuda oficial do Chrome](https://support.google.com/chrome/answer/9658361?co=GENIE.Platform%3DAndroid&hl=pt-BR)

## Rotina diária

1. Registre cada venda com seu valor final, descrição, data e hora.
2. Marque a conferência como Pendente, Correto ou Divergente.
3. Ao terminar o expediente, confira o total pessoal com o relatório autorizado da empresa, considerando descontos, devoluções e cancelamentos.
4. Solicite esclarecimentos sobre diferenças, sem acusações precipitadas.
5. Exporte um backup JSON e guarde-o fora do navegador.

## Backup e recuperação

Em **Backup e relatórios**, use **Compartilhar backup / salvar em Arquivos**. No iPhone, selecione iCloud Drive (se habilitado); no Android, salve em uma pasta ou serviço de armazenamento particular. Também é possível compartilhar o JSON com uma pessoa de confiança. Confirme que o arquivo realmente foi salvo antes de marcar **Confirmar cópia externa guardada**. Mantenha cópias de datas diferentes.

Para recuperar em outro aparelho, instale o aplicativo, abra pelo ícone e selecione **Importar backup**. O JSON completo preserva registros e histórico; CSV serve para relatórios, não substitui o backup. O JSON também pode ser importado no dashboard desktop WMK separado.

## Segurança, funcionamento e publicação

A versão 2 mantém cópias em IndexedDB e localStorage, com revisão para selecionar a cópia mais recente, versão anterior e snapshots diários internos no IndexedDB. A versão 1 é lida automaticamente na mesma origem e perfil. A importação mescla por ID e mantém o registro local em conflitos, guardando a versão importada conflitante no histórico. Não use várias abas simultaneamente. As duas cópias locais podem desaparecer juntas caso o iOS limpe dados do site; não são backups externos.

Ao final de cada expediente: abra Backup e relatórios > Compartilhar backup / salvar em Arquivos > Salvar em Arquivos > iCloud Drive (se habilitado) ou envie a pessoa de confiança. Confira o arquivo fora do aplicativo e marque Confirmar cópia externa guardada. Guarde versões de dias diferentes. A confirmação é manual; não há sincronização automática com iCloud nem servidor remoto. CSV é um relatório do período filtrado, não um backup completo. Para recuperar em outro telefone, use Importar backup e selecione o JSON. Nunca coloque backups no repositório público. Não inclua dados pessoais de clientes. Use bloqueio de tela. Os registros são editáveis e não constituem prova independente.

- Não publique backups, registros pessoais ou credenciais no GitHub.
- Não desinstale nem limpe os dados do navegador antes de exportar um backup.
- Os dados não são sincronizados automaticamente entre aparelhos.
- Não inclua dados pessoais de clientes.

Para publicar uma cópia do projeto: envie os arquivos para a raiz da branch `main`, acesse Settings > Pages > Deploy from a branch > main > / (root) > Save.

## Desenvolvimento e teste

Execute `python -m http.server 8000` na raiz e abra http://localhost:8000. Teste com dados fictícios em um perfil separado: persistência, offline após o carregamento inicial, exportação e restauração. Service workers exigem HTTPS ou localhost.

## Créditos e licença

**Walney Moreira Klein — walneyk@hotmail.com**

Licença MIT. A sincronização remota ainda não está implementada.
