Existem algumas formas de encontrar esses gráficos de backgrounds:

* Utilizando o debugger do emulador [no$gba](https://problemkaputt.de/gba.htm)
* Usando varredura por gráficos comprimidos através de [LZ77 Restructor 2](https://www.romhacking.net/utilities/973/) ou [LazyDS](https://www.romhacking.net/utilities/1131/)

As seções abaixo contém detalhes sobre cada um dos métodos.

# Utilizando o debugger do emulador [no$gba](https://problemkaputt.de/gba.htm)

O emulador [no$gba](https://problemkaputt.de/gba.htm) contém um debugger extremamente poderoso, sendo vastamente usado por romhackers para fins diversos. Com o devido conhecimento de GBA e de depuração, é possível encontrar offsets de gráficos de backgrounds por lá. Mas é algo bastante trabalhoso e que requer bastante conhecimento da arquitetura do GBA.

Por cortesia do denim, os passos abaixo explicam como conseguimos encontrar gráficos de backgrounds, especificamente mirado para o MegaMan Battle Network 3:

1. Abra a rom do Megaman Battle Network 3, na versão "white".
2. Chegue próximo do local onde o background se encontra, mas não entre nele ainda.
3. Pause o emulador, vá na janela principal do no$gba, e aperte Keypad /, para o jogo avançar um frame e sair do modo Thumb para entrar no modo ARM.
4. Adicione um breakpoint no endereço 08022C5C (só funciona em modo ARM).
5. Continue a emulação, e entre no local onde o background se encontra, mencionado no item 2.
6. Se feito corretamente, o jogo parará no breakpoint e você encontrará o endereço do ponteiro no registrador R3. Será um offset começando com 08. Somente a parte dos 3 bytes após o 08 que são relevantes.

![image](https://github.com/user-attachments/assets/24fb1cdb-5a08-4875-8afd-9929ac4c80df)

Com isso, você conseguirá encontrar os ponteiros de qualquer gráfico de backgrounds. Com o offset dos ponteiros em mãos, podemos extrair e remontá-los com esta ferramenta, e reinseri-los no final da rom por remanejar seus ponteiros de acordo.

Vale citar que os passos acima se aplicam apenas para o MMBN3 versão White, e que para outros jogos e versões, o offset do item 4 muito provavelmente mudará. O mesmo também pode valer para o registrador do passo 6, que também pode ser diferente.

# Usando varredura por gráficos comprimidos através de [LZ77 Restructor 2](https://www.romhacking.net/utilities/973/) ou [LazyDS](https://www.romhacking.net/utilities/1131/)

Quando estamos lidando com dados comprimidos em LZSS 0x10, que é uma compressão de BIOS padrão do GBA, existem ferramentas capazes de fazer varreduras em ROMs de GBA, e listar todos os offsets dos gráficos comprimidos, possibilitando encontrar vários gráficos sem precisar debugar.

Dois exemplos muito bons são o [LZ77 Restructor 2](https://www.romhacking.net/utilities/973/) e o [LazyDS](https://www.romhacking.net/utilities/1131/). Quando uma rom de GBA é aberta nelas por exemplo, você consegue ver a lista de offsets na esquerda:

![image](https://github.com/user-attachments/assets/b809d707-5ddb-4220-809d-07c57bb3e762)
![image](https://github.com/user-attachments/assets/272accae-22b5-43c0-901c-5be32a8435d4)

Essas mesmas ferramentas também conseguem inserir de volta gráficos comprimidos, mas tem uma pegadinha: a inserção só é possível se, ao serem recomprimidos, os dados editados não estejam maiores do que os originais. Se tiver maior (e são altas as chances disso), é preciso remanejar seus ponteiros pra inserir elas em uma área livre no final da rom, o que funciona bem para gráficos comprimidos comuns, mas não para os contêiners de backgrounds.

Normalmente, os ponteiros apontam para o primeiro byte de um gráfico comprimido. Mas para os gráficos de backgrounds do MMBN, como explicado na [parte técnica](https://github.com/leomontenegro6/mmbn-bg-graphic-unpacker?tab=readme-ov-file#parte-t%C3%A9cnica), os ponteiros apontam não para os gráficos comprimidos em si, mas para o primeiro byte do seu cabeçalho ao invés. Então, uma forma meio "inortodoxa" que eu usei para tentar encontrar alguns backgrounds foi basicamente procurar por headers situados 9 bytes antes de um determinado gráfico comprimido, e em seguida tentar procurar por um ponteiro apontando para o mesmo. Nem sempre funciona, mas pode quebrar um galho às vezes.

Aqui alguns passos ilustrando como essa "técnica" pode ser aplicada:

1. Utilizando [LZ77 Restructor 2](https://www.romhacking.net/utilities/973/) ou [LazyDS](https://www.romhacking.net/utilities/1131/), localize o offset de um gráfico comprimido que se pareça com tiles de background de uma determinada localidade de um jogo.
2. Abra a ROM com um editor hexadecimal qualquer (ex.: HxD). Depois pegue o offset do gráfico comprimido no passo 1, e vá até ele no editor hexadecimal.
3. Estando no offset do gráfico comprimido no passo 2, volte 9 bytes atrás (3 DWORDs) e verifique se os bytes em questão se assemelham a um header do contêiner citado [nessa página](https://github.com/leomontenegro6/mmbn-bg-graphic-unpacker/wiki/Formato-do-cabe%C3%A7alho-dos-cont%C3%AAiners).
4. Anote esse novo offset, e procure na rom por um ponteiro relativo de 3 bytes que por acaso aponte para este offset.
5. Se encontrar um ponteiro, pegue então o novo offset desse ponteiro e tente usar o unpacker pra ver se ele consegue extrair esse gráfico. Se não encontrar um ponteiro, volte ao passo 1 e tente novamente com o offset de outro gráfico comprimido.

Por exemplo, digamos que eu queira procurar esse gráfico de background abaixo, para editar esse "NAL" (Netopia Air Lines) para "ALA" (Ameropa Air Lines), dentro do "MegaMan Battle Network 2", versão americana:

![image](https://github.com/user-attachments/assets/aa56b54a-9fb3-4609-a1de-eee10aa5fb1d)

Primeiro eu uso o mGBA para exportar a paleta do background desse gráfico, o que vai me facilitar na procura do gráfico depois:

![image](https://github.com/user-attachments/assets/aab5fb7a-51fa-454f-b2ea-c20d2409eea7)

Em seguida, eu uso o visualizador de ladrilhos (tiles) do mGBA, para ter uma noção de como os tiles embaralhados do background devem parecer na rom. Mudei a paleta de acordo (a #1, segunda), o que me deu uma visualização mais ou menos assim:

![image](https://github.com/user-attachments/assets/4d32b1d0-69a8-4314-9cdf-4590261bd04e)

Tendo essas duas informações em mãos, agora posso usar o LazyDS ou LZSSRestructor para procurar pelo gráfico. Nesse exemplo vou usar o LazyDS, que é mais poderoso e versátil. Primeiramente eu abro a rom do jogo e configuro para vasculhar apenas por gráficos comprimidos em LZSS 0x10:

![image](https://github.com/user-attachments/assets/7e01fc50-de68-4727-ae76-d5427781fdb9)

Em seguida, vamos importar a paleta do mGBA por ele:
1. Na direita da janela, clique em "Carregar Paleta" e aponte para o arquivo .pal exportado pelo mGBA
2. Na esquerda da janela, em "Paleta", escolha a opção "Paleta de Arquivo Externo" e mude o índice de 0 pra 1 (para escolher a segunda paleta, conforme visto no mGBA anteriormente).

Após ter feito isso, vamos analisar os resultados da varredura. Na esquerda da janela, em "Controle", vá em "Índice" e avance o número aos pontos. Isso lhe permitirá vasculhar todos os gráficos comprimidos em LZSS 0x10, bem como visualizá-los também. Agora é a hora que teremos que procurar por centenas de índices, até encontrar o gráfico que estamos procurando.

Após ter configurado a paleta de acordo, e ter passado alguns minutos procurando, finalmente encontrei no índice 255 o seguinte gráfico:

![image](https://github.com/user-attachments/assets/b66975e8-8527-477e-84bd-37a9837ca9a8)

O gráfico está aí, mas ao tentar aplicar a técnica acima, não tive resultado. Isso é porque ele não é o primeiro gráfico do contêiner, e sim o segundo. Então, se eu for no LazyDS e pegar o gráfico de índice imediatamente inferior a este (254), eu me deparo com este gráfico referente a animações de relógio ao fundo que também fazem parte do contêiner:

![image](https://github.com/user-attachments/assets/92e10d05-6ad0-456e-8449-482ae1ef4618)

Ao pegar o offset 0x516038 do gráfico comprimido, eu me deparo com isso:

![image](https://github.com/user-attachments/assets/8923582c-7590-45bc-8d25-c8063519c3a6)

Os quatro bytes selecionados são o cabeçalho de um gráfico comprimidos em LZSS 0x10. Ele sempre começa com o byte 0x10, e os 3 bytes seguintes definem o tamanho dos dados descomprimidos. Mas o que estamos procurando são os 9 bytes imediatamente antes desse gráfico comprimido:

![image](https://github.com/user-attachments/assets/18da0fa6-4e47-45ea-8b13-9986bdaf4cd5)

Esses bytes sim possuem bastantes semelhanças com outros headers, e o seu offset é 0x516014. Se eu inverter seus bytes e procurar por 14 60 51 08, eu encontro não um, mas cinco ponteiros:

![image](https://github.com/user-attachments/assets/a4172d72-05b0-4558-9da9-38c4c2447a32)

Provavelmente são cinco porque, ao acessar essa área na rede, ela é dividida em cinco áreas. Mas o que nos importa é que temos o offset de um dos ponteiros, que é 0x01F678. Com o offset em mãos, você já consegue extrair ele pelo unpacker com o comando abaixo, passando o offset sem os zeros à esquerda:

```cmd
unpacker.exe -ds -f "../../Mega Man Battle Network 2 (USA).gba" -p 1f678
```

Daí em diante, é só editar, reempacotar, e inserir numa área livre da rom, preferencialmente via ARMIPS.