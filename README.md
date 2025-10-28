# TrabalhoCriptografiaRSA
## Mini-Aula sobre Criptografia RSA

A criptografia RSA é uma forma de criptografia assimétrica (ou criptografia de chave pública), o que significa que ela utiliza duas chaves diferentes — uma chave pública para criptografar e uma chave privada para descriptografar.

O algoritmo foi desenvolvido no Instituto de Tecnologia de Massachusetts (MIT) em 1977, recebendo o nome de seus criadores: Rivest, Shamir e Adleman (RSA). Foi um dos primeiros sistemas de chave pública usados amplamente no mundo, e hoje serve como espinha dorsal para a comunicação digital segura em todo o planeta.

O RSA surgiu para resolver um problema fundamental na criptografia: como enviar uma mensagem codificada para alguém sem que as partes precisassem compartilhar o código secretamente antecipadamente. Sua segurança se baseia na dificuldade computacional de fatorar números primos grandes. O algoritmo depende da premissa de que é relativamente fácil de computar em uma direção (criptografia), mas extremamente difícil de reverter sem a chave privada (função de porta de armadilha).

Para a criptografia e descriptografia funcionarem, o RSA também usa princípios e operações matemáticas como a Exponenciação Modular Rápida, o Teorema de Euler e o Algoritmo Euclidiano.

## Termos Fundamentais do RSA

O processo de geração de chaves é a fundação do RSA, e os seguintes elementos são essenciais para que o processo de criptografia funcione:

*"p"* e *"q"*: são dois números primos distintos, grandes e aleatórios (são privados)

*"n"*: chamado de Módulo, é o produto de "p" e "q" (é público)

*"ϕ(n)"*: chamado de Função Totiente de Euler, é calculado por "(p-1) (q-1)" (é privado)

*"e"*: chamado de Expoente Público, é um número que não compartilha divisores com "ϕ(n)" (exceto 1), frequentemente usado os números 3, 17 ou 65537 (é público)

"*d*": chamda de Expoente Privado, é o inverso modular de "e" módulo ϕ(n) (é privado)

"*M*": mensagem original convertida para forma númerica, através da tabela ASCII (pode ser pública ou privada, dependendo do contexto)

"*C*": é o texto cifrado, a mensagem criptografada (é publico)

## Processo de Criptografia

O remetente usa a chave pública (e, n) do destinatário para criptografar a mensagem numérica "M":
1. *Conversão*: A mensagem de texto é convertida no número M, onde obrigatoriamente M<n.
2. *Cálculo*: O texto cifrado "C" é calculado usando a fórmula de exponenciação modular rápida: C=Mᵉ mod n
3. *Transmissão*: O texto cifrado "C" é enviado ao destinatário.

## Processo de Descriptografia

O destinatário usa sua chave privada (d, n), que é mantida em segredo, para recuperar a mensagem original M:
1. *Cálculo*: O destinatário aplica a fórmula de descriptografia, utilizando o expoente privado d: M=Cᵈ mod n
2. *Recuperação*: O número M é o número da mensagem original.
3. *Conversão Reversa*: O número M é convertido de volta para o texto simples.

## Exemplo

*p* = 17 

*q* = 11

*n* = 187

*ϕ(n)* = 160

*e* = 7

*d* = 23

*Chave Pública* = (7, 187)

*Chave Privada* = (23, 187)

*Texto Simples* = "X"

*Mensagem* (convertida do ASCII) = 88



*Cálculo Criptografia*: C = 88⁷ mod 187: 
*C* = 11


*Cálculo Descriptografia*: M = 11²³ mod 187:
*M* = 88

## Aplicação do RSA 

O RSA é amplamente utilizado em diversos protocolos e serviços que garantem comunicações seguras:
1. *Handshakes SSL/TLS (HTTPS)*: É usado para proteger sites, permitindo a troca segura de um segredo compartilhado (chave simétrica) que será utilizado para a sessão.
2. *Assinaturas Digitais*: Permite a autenticação de identidades e a verificação de que uma mensagem ou arquivo não foi alterado.
3. *E-mails e VPNs Seguros*: Serviços como o Pretty Good Privacy (PGP) e a criptografia de VPN utilizam o RSA durante a fase de handshake ou para proteger e-mails.
4. *Criptografia Híbrida*: Embora o RSA seja mais lento que métodos simétricos como o AES, ele é frequentemente usado para criptografar a chave simétrica que, por sua vez, criptografará os dados maiores.
