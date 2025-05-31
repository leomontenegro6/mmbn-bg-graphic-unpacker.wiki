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

TODO