# Caixinha Tutorial 3D

Tutorial independente da Caixinha Colaborativa, com animação 3D em CSS, locução feminina em português brasileiro e simulações de cliques sincronizadas com cada etapa.

Durante a locução, o tutorial exibe uma réplica ampla da tela operacional correspondente — dashboard, matriz de aportes, formulário de empréstimo, CDB, rateio, participantes, configuração Master ou Google Sheets. O cursor percorre os controles, destaca a funcionalidade, simula o clique e exibe estados de preenchimento, confirmação e sincronização. A simulação é visual e não altera dados reais.

## Publicar no GitHub e Vercel

1. Crie um novo repositório, por exemplo `caixinha-tutorial`.
2. Copie para a raiz do repositório os arquivos `index.html`, `tutorial.css`, `tutorial.js` e a pasta `audio/`.
3. Faça o commit e o push para o GitHub.
4. Na Vercel, selecione **Add New Project**, importe esse repositório e use as configurações padrão para um site estático.
5. Publique o projeto e copie a URL, por exemplo `https://caixinha-tutorial.vercel.app/`.

Não é necessário build, Node.js ou configuração de framework.

## Conectar à aplicação principal

Na aplicação principal, use a URL pública do projeto Vercel na constante `TUTORIAL_URL`. O botão **Guia 3D** abrirá o tutorial em uma nova aba.

Os áudios são arquivos WAV separados, carregados por caminhos relativos. Isso mantém o HTML principal pequeno e permite substituir uma locução individual sem reembutir a aplicação inteira.
