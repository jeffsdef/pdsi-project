# Remoção de ruído e suavização de imagens

Projeto de PDSI do IFAL Campus Arapiraca, por Jefferson Santos, José Davi e Gabriel Sousa.

Compara os filtros de média, mediana, gaussiano e bilateral em seis imagens com ruído gaussiano e sal e pimenta. Os resultados incluem painéis lado a lado e um gráfico de PSNR médio. Quanto maior o PSNR, menor o erro em relação à imagem original.

**Execução.** Abra [pdsi_project.ipynb](pdsi_project.ipynb) no Google Colab e selecione **Ambiente de execução → Executar tudo**. Os painéis, o gráfico e o CSV ficam em `resultados/`.

## Blocos de código

1. **Preparar o Colab.** Clona o repositório se ele ainda não estiver no Colab e entra na pasta do projeto.
2. **Instalar as bibliotecas.** Instala OpenCV para ler e filtrar imagens, NumPy para simular ruídos e calcular o PSNR e Matplotlib para exibir os painéis e o gráfico.
3. **Configurar o experimento.** Define as seis imagens, as pastas e os quatro filtros. A semente 42 permite repetir os sorteios. O ruído gaussiano usa desvio padrão 20, o sal e pimenta usa 5% de probabilidade por pixel e os filtros usam janela ou diâmetro de 3 pixels.
4. **Carregar imagens e simular ruídos.** Lê cada foto em cores e cria duas versões. A primeira soma perturbações gaussianas aos canais de cor. A segunda sorteia pixels para trocar por preto ou branco.
5. **Calcular o PSNR e montar os painéis.** Usa o erro quadrático médio entre cada versão e a original para calcular o PSNR em dB. Salva um painel com a original, a entrada ruidosa e as quatro saídas filtradas lado a lado.
6. **Executar o experimento e exportar o CSV.** Percorre as seis fotos e aplica os quatro filtros à mesma entrada de cada tipo de ruído. Gera os painéis e salva os valores por imagem, ruído e método em `resultados/psnr.csv`, incluindo a entrada sem filtro.
7. **Comparar os filtros no gráfico.** Calcula o PSNR médio das seis fotos para cada método, por tipo de ruído. A estrela marca o filtro com maior média e a barra cinza representa a entrada sem filtro. Salva o gráfico em `resultados/comparacao_psnr.png`.

**Enunciado.** A comparação no domínio espacial está no notebook. A avaliação com o conjunto Kodak e a análise no domínio da frequência estão pendentes. O notebook usa OpenCV, NumPy e Matplotlib. SciPy é citada no enunciado.
