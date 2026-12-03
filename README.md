# Remoção de ruído e suavização de imagens

Projeto de PDSI do IFAL Campus Arapiraca. Jefferson Santos, José Davi e Gabriel Sousa.

[Clique aqui para ir aos slides](https://www.canva.com/design/DAHcm6qy59I/DbMJhSIkTGgAk21eVfWMBw/view?utm_content=DAHcm6qy59I&utm_campaign=designshare&utm_medium=link2&utm_source=uniquelinks&utlId=hf0f0a82649)

Compara média, mediana, gaussiano e bilateral em cinco imagens do [conjunto Kodak](https://www.r0k.us/graphics/kodak/), com ruído gaussiano e sal e pimenta. A avaliação compara os resultados visualmente no domínio espacial e mede a potência em altas frequências com a FFT. O PSNR complementa a comparação visual com uma medida de fidelidade à imagem original. A amostra foi limitada a cinco imagens (kodim01 a kodim05) para reduzir a quantidade de painéis.

Abra [pdsi_project.ipynb](pdsi_project.ipynb) no Google Colab e selecione **Ambiente de execução → Executar tudo**. A primeira execução baixa as imagens Kodak. Os 10 painéis, o arquivo `psnr.csv` e os dois gráficos ficam em `resultados/`.

## Blocos de código

1. **Preparação.** Clona o repositório se necessário e entra na pasta do projeto.
2. **Dependências.** Instala OpenCV, NumPy, SciPy e Matplotlib para a execução em Python.
3. **Configuração.** Define as cinco imagens, a semente 42, os quatro filtros e os parâmetros do teste.
4. **Imagens e ruídos.** Carrega as imagens Kodak, baixando as que faltam, e simula ruído gaussiano (desvio padrão de 20) e sal e pimenta (5% de probabilidade por pixel).
5. **Métricas e painéis.** Calcula o PSNR e usa a FFT da SciPy para medir a potência a partir de 0,25 ciclo/pixel. Monta os painéis lado a lado.
6. **Experimento.** Aplica os filtros às mesmas entradas e salva os painéis e as métricas em `resultados/`. O CSV registra as duas métricas por imagem, ruído e método, incluindo a entrada sem filtro.
7. **Análise em frequência.** Gera `comparacao_frequencias.png` com a variação média da potência em altas frequências para cada filtro e tipo de ruído. Em relação à original, 0 dB indica potência igual, valores positivos indicam aumento e negativos indicam atenuação.
8. **Gráfico de PSNR.** Gera `comparacao_psnr.png` e marca com uma estrela o filtro com maior PSNR médio para cada ruído.
