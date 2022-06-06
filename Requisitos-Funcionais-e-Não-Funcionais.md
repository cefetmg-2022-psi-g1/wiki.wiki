# Requisitos Funcionais

|#| Código -  Nome do Requisito | Descrição do Requisito|
|:-:|:-|:-|
| 1 | RF01 - Teclado de caracteres especiais | O sistema deve disponibilizar um teclado com os caracteres especiais necessários para inserção do texto a ser traduzido. |
| 2 | RF02 - Converter texto | O sistema deve receber um texto pela entrada do teclado e convertê-lo para texto em Braille. |
| 3 | RF03 - Converter arquivos texto  | O sistema deve receber um arquivo texto e convertê-lo para texto em Braille (.txt, .pdf, etc). |
| 4 | RF04 - Gerar PDF em Braile  | O usuário deve ser capaz de criar conta no sistema para salvar suas traduções. |
| 5 | RF05 - Criar conta  | Opção de criar conta no sistema para salvar traduções.  |
| 6 | RF06 - Gerar arquivo para impressão de Braile | O sistema deve gerar arquivo compatível com impressora de Braille. |
| 7 | RF07 - Reconhecimento de imagem | O sistema deve oferecer a funcionalidade de reconhecimento de imagem e conversão para texto a ser traduzido. |
| 8 | RF08 - Desenhar elemento químico | O sistema deve permitir que o usuário desenhe moléculas químicas em um quadro. |

# Requisitos Não-Funcionais

|#| Código -  Nome do Requisito | Descrição do Requisito|
|:-:|:-|:-|
| 1 | RNF01 - Disponibilidade  | O sistema deve ter 99% de disponibilidade.  |
| 2 | RNF02 - Limite no tamanho de arquivos recebidos  | O tamanho máximo dos arquivos enviados pelo usuário deve ser 500mb. |
| 3 | RNF03 - Limite no tamanho de arquivos gerados  | O tamanho máximo dos arquivos gerados pela aplicação deve ser 1gb.  |
| 4 | RNF04 - Tempo de tradução | A tradução de cada byte não deve levar mais que 300ms para ser feita. |
| 5 | RNF05 - Utilizar Ajax na tradução  | A tradução pela entrada do teclado deve ser feita byte a byte, utilizando Ajax para atualizá-la a cada mudança na entrada do usuário.  |