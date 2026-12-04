# Análise temática · Avaliação pós-estadia

Aplicação web para analisar o feedback dos hóspedes de uma unidade de alojamento. Junta duas fontes, as respostas ao inquérito pós-estadia (Google Forms) e o feedback ouvido no hotel, e organiza-as por temas, com recomendações e relatórios por período.

A aplicação é um único ficheiro HTML: [`01_App/analise-pos-estadia.html`](01_App/analise-pos-estadia.html).

## Como usar

1. Descarregue o ficheiro `analise-pos-estadia.html`.
2. Abra-o no Google Chrome (duplo clique). Não precisa de instalação, servidor nem login.

## Funcionalidades

### 1. Carregar e registar
- **Respostas do Google Forms:** arraste o CSV exportado do Forms (*Respostas → Mais → Descarregar respostas (.csv)*). As perguntas abertas ("o que mais gostou", "o que poderia ser melhor" e "outras partilhas") são detetadas pelo título e podem ser ajustadas à mão.
- **Feedback recebido no hotel:** formulário para registar elogios, críticas, reclamações e sugestões ouvidos de forma verbal, com data e etiquetas opcionais.

### 2. Recomendações
Gera recomendações a partir dos três temas com mais menções negativas, no período e na fonte escolhidos. Cada recomendação diz o que fazer e o que medir no ciclo seguinte. O texto pode ser editado, e as edições mantêm-se ao mudar de período.

### 3. Relatórios
- **Por fonte:** inquérito e feedback no hotel lado a lado, com contagens, gráfico e tabela de menções positivas e negativas por tema. As fontes não são somadas, para evitar duplicações. Clicar numa cor do gráfico mostra os registos por trás dela.
- **Relatório por data:** guarda relatórios de um período, compara com o período anterior e mantém um histórico.
- **Exportação:** CSV dos registos codificados e relatório em Markdown (descarregar ou copiar).

## Temas analisados

Limpeza e higiene · Atendimento e receção · Conforto e equipamentos · Comunicação e informação · Relação qualidade-preço · Localização e acessibilidade · Restauração e pequeno-almoço · Lazer e animação · Quartos e instalações · Manutenção e funcionamento · Reservas e processos administrativos · Descontos, fidelização e benefícios · Outro

## Como a classificação funciona

- **Palavras-chave (por omissão):** cada resposta é associada aos temas cujas palavras-chave contém. Funciona em qualquer navegador.
- **IA integrada do Chrome (opcional):** se o Chrome tiver a Prompt API disponível, pode marcar a opção para classificar as respostas do inquérito com o modelo de IA do próprio dispositivo. Se não estiver disponível, a aplicação usa as palavras-chave.

Uma resposta conta uma vez por tema. O feedback registado no hotel é classificado por palavras-chave, sem IA.

## Dados

Os registos ficam guardados no `localStorage` do navegador onde a aplicação é aberta. Para começar do zero, apague os dados do site no navegador.

Ao registar feedback no hotel, escreva apenas o conteúdo: não inclua nomes de hóspedes nem números de quarto.

## Limitações

- Com amostras pequenas, os temas indicam tendências e não certezas.
- A classificação deve ser validada por uma pessoa.
- A análise por palavras-chave não distingue negações nem ironia.
- O feedback verbal é um registo informal e não substitui o inquérito.
- As recomendações são benefícios esperados, não resultados comprovados.
