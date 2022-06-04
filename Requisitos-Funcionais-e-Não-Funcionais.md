# Requisitos Funcionais

|#| Código -  Nome do Requisito | Descrição do Requisito|
|:-:|:-|:-|
| 1 | RF01 - Banco de dados  |Criar um banco de dados com os caracteres Braile correspondentes aos caracteres necessários.|
| 2 | RF02 - Teclado de caracteres especiais | Disponibilizar um teclado com os caracteres especiais necessários para inserção do texto a ser traduzido. |
| 3 | RF03 - Converter texto  |Receber um texto pela entrada do teclado e convertê-lo para texto em Braile.|
| 4 | RF04 - Converter arquivos texto  | Receber um arquivo texto e convertê-lo para texto em Braile  (.txt, .pdf, etc).|
| 5 | RF05 - Gerar PDF em Braile  | Disponibilizar a opção para o usuário fazer o download de um arquivo .pdf traduzido para Braile |
| 6 | RF06 - Criar conta  | Opção de criar conta no sistema para salvar traduções.  |
| 7 | RF07 - Gerar arquivo para impressão de Braile | Gerar arquivo compatível com impressora de Braile. |
| 8 | RF08 - Reconhecimento de imagem | Funcionalidade de reconhecimento de imagem e conversão para texto a ser traduzido. |
| 9 | RF09 - Desenhar elemento químico | O sistema deve permitir que o usuário desenhe moléculas químicas em um quadro. |

# Requisitos Não-Funcionais

|#| Código -  Nome do Requisito | Descrição do Requisito|
|:-:|:-|:-|
| 1 | RNF01 - Disponibilidade  | O sistema deve ter 99% de disponibilidade.  |
| 2 | RNF02 - Limite no tamanho de arquivos recebidos  | O tamanho máximo dos arquivos enviados pelo usuário deve ser 500mb. |
| 3 | RNF03 - Limite no tamanho de arquivos gerados  | O tamanho máximo dos arquivos gerados pela aplicação deve ser 1gb.  |
| 4 | RNF04 - Tempo de tradução | A tradução de cada byte não deve levar mais que 300ms para ser feita. |
| 5 | RNF05 - Utilizar Ajax na tradução  | A tradução pela entrada do teclado deve ser feita byte a byte, utilizando Ajax para atualizá-la a cada mudança na entrada do usuário.  |