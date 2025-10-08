Une Proposition (énoncé booléen) est un énoncé qui est Vrai ou Faux
	V=1 & F=0
		~={green}A)=~ 2 est pair
		~={red}B)=~ x ≤ 3
		~={green}C)=~ Montréal est la capital du Canada
		~={red}D)=~ Quel jour sommes-nous?
	Circuits de base:
		Inverseur (négation, «not», $\overline{x}$):
		OU (disjonction, «or», V, +):
		ET (conjonction, «and», Λ, X)

~={blue}Table de vérité=~:
	représente les expression logique et de les calculer tout les valeurs quelle peuvent prendre

S = $yV(\overline{x}Λ\overline{z})$ 

Le conditionnelle (ou l'implication): =>
	Soit p et q deux proposition. La proposition p => q qui le lit « si p alors q » est fausse lorsque p est vraie et que q est fausse et elle est vraie dans tous les autres cas
		P est appelée l' hypothèse 
		Q est appelée la conclusion 


Biconditionnelle <=>
«P si seulement si Q»

Tautologie: toujours vrais 

Contradiction: toujours faux 


| Loi                       | Formule 1 ($\lor$)                                      | Formule 2 ($\land$)                                     |
| ------------------------- | ------------------------------------------------------- | ------------------------------------------------------- |
| Idempotence               | $p \lor p = p$                                          | $p \land p = p$                                         |
| Commutativité             | $p \lor q = q \lor p$                                   | $p \land q = q \land p$                                 |
| Associativité             | $(p \lor q) \lor r = p \lor (q \lor r)$                 | $(p \land q) \land r = p \land (q \land r)$             |
| Distributivité            | $p \land (q \lor r) = (p \land q) \lor (p \land r)$     | $p \lor (q \land r) = (p \lor q) \land (p \lor r)$      |
| Identité                  | $p \lor 1 = 1,\; p \lor 0 = p$                          | $p \land 1 = p,\; p \land 0 = 0$                        |
| Complémentarité           | $p \lor \overline{p}  = 1$                              | $p \land \overline{p} = 0$                              |
| Involution                | $\overline{\overline{p}} = p$                           |                                                         |
| Lois de De Morgan         | $\overline{p \lor q} = \overline{p} \land \overline{q}$ | $\overline{p \land q} = \overline{p} \lor \overline{q}$ |
| Négation de l’implication | $\overline{p \Rightarrow q} = p \land \overline{q}$     |                                                         |

