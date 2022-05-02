# Interface de usuário [Principal]

## Leiaute sugerido
> Esboço da interface [nome da interface I]

## Campos
|#| Nome	| Descrição | Valores válidos | Tipo | Restrições |
|:-:|:-|:-|:-|:-|:-|			
|1| Input | Input que recebe o texto a ser traduzido| Caracteres da tabela ASCII | Texto | 10⁶ caracteres |
|2| Output| Output que mostra a saída do texto traduzido| Caracteres da tabela ASCII | Texto | Apenas texto Braille |
|3| Input arquivos | Input que recebe arquivos a serem traduzidos | Arquivos tipo texto | Arquivo | .pdf, .txt, .docx |

## Comandos
|#| Nome | Ação | Restrições |
|:-:|:-|:-|:-|
|1| Traduzir | Converte o texto do campo input para Braille e mostra no output | Apenas disponível se houver texto no input |		
|2| Output arquivos | Output que baixa arquivo com o texto traduzido | Apenas disponível se houver texto no output |
|3| Alto contraste | Comando que transforma as cores do site para Alto Contraste | Não se aplica |
|4| Menu | Comando que mostra o menu com informações sobre o site | Não se aplica |

