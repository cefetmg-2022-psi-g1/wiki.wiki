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
| 9 | RF09 - Exibir tabela periódica | O sistema deve exibir e converter todos os elementos da tabela periódica para Braile. |
| 10 | RF10 - Contatar desenvolvedores | O sistema deve permitir que o usuário entre em contato com os desenvolvedores. |
| 11 | RF11 - Tutorial | O sistema deve disponibilizar um tutorial de navegação. |
| 12 | RF12 - Histórico | O sistema deve permitir que usuários logados tenham acesso ao seu histórico de traduções. |

# Requisitos Não-Funcionais

|#| Código -  Nome do Requisito | Descrição do Requisito|
|:-:|:-|:-|
| 1 | RNF01 - Disponibilidade  | O sistema deve ter 99% de disponibilidade.  |
| 2 | RNF02 - Limite no tamanho de arquivos recebidos  | O usuário deve ser capaz de enviar arquivos com tamanho máximo de 70mb. |
| 3 | RNF03 - Limite no tamanho de arquivos gerados  | O sistema deve gerar arquivos com tamanho máximo de 200mb.  |
| 4 | RNF04 - Tempo de tradução | O sistema deve traduzir cada byte em um limite de 300ms. |
| 5 | RNF05 - Utilizar Ajax na tradução  | O sistema deve realizar a tradução da entrada do teclado byte a byte, utilizando Ajax para atualizá-la a cada mudança na entrada do usuário.  |