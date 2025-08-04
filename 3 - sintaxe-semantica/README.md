# CasaLang - Linguagem para Automação Residencial

## Gramática BNF:

<programa> ::= <instrucao>*
<instrucao> ::= <acao> | <condicional> | <definicao>
<acao> ::= "ligar" <dispositivo> <parametros>? ";"
<condicional> ::= "se" "(" <condicao> ")" "{" <instrucao>* "}"
<definicao> ::= <tipo> <identificador> "=" <valor> ";"
<dispositivo> ::= <identificador>
<parametros> ::= "," <valor>
<condicao> ::= <identificador> <operador> <valor>
<operador> ::= "==" | ">=" | "<="
<tipo> ::= "temperatura" | "hora"
<valor> ::= <numero> | <string>
 
## Análise Léxica - Tokens:

temperatura_ideal = 23;          // TIPO, ID, ASSIGN, NUM, SEMICOLON
ligar(arcondicionado, 23);       // KEYWORD, LPAREN, ID, COMMA, NUM, RPAREN, SEMICOLON
se (hora_atual >= 7) {           // IF, LPAREN, ID, GTE, NUM, RPAREN, LBRACE
    ligar(cafeteira);            // KEYWORD, LPAREN, ID, RPAREN, SEMICOLON
}                                // RBRACE
 
## Análise Sintática - Árvore:

Programa
├── Definição
│   ├── temperatura_ideal = 23
└── Condicional
    ├── Condição: hora_atual >= 7
    └── Bloco
        └── Ação: ligar(cafeteira)
 
## Análise Semântica:
●	Verificação de tipos: temperatura só aceita números
●	Contexto: cafeteira deve ser dispositivo válido
●	Escopo: variáveis definidas antes do uso
