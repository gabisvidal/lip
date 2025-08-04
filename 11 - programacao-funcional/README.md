``` prolog
% Definição de relações de parentesco
pai(joao, pedro).
pai(pedro, ana).
pai(pedro, carlos).
mae(helena, maria).
mae(helena, pedro).
mae(maria, ana).
mae(maria, carlos).

% Regras: definições de relacionamentos
pai_ou_mae(X, Y) :- pai(X, Y).
pai_ou_mae(X, Y) :- mae(X, Y).

% Definição de avô/avó
avo(X, Z) :-
    pai_ou_mae(X, Y), % X é pai/mãe de Y
    pai_ou_mae(Y, Z). % Y é pai/mãe de Z

% Definição de irmão
irmao(X, Y) :-
    pai_ou_mae(Z, X), % Z é pai/mãe de X
    pai_ou_mae(Z, Y), % Z é pai/mãe de Y
    X \= Y. % X é diferente de Y

% Definição de ancestral (recursiva)
ancestral(X, Y) :- pai_ou_mae(X, Y). % Caso base
ancestral(X, Y) :- pai_ou_mae(X, Z), ancestral(Z, Y). % Caso recursivo

% Consultas de exemplo:
% ?- pai(joao, X). % Quem são os filhos de João?
% ?- avo(X, ana). % Quem são os avós de Ana?
% ?- irmao(maria, pedro). % Maria e Pedro são irmãos?
% ?- ancestral(X, ana). % Quem são os ancestrais de Ana?
