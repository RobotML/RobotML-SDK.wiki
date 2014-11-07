# Welcome to the RobotML-platform wiki!

This wiki allows exchange of information concerning the parts of the development that are not part of the eclipse repository. The different sections hereafter are
* providing information on the methodology to follow if you wnat to make your contribution part of the eclipse extra feature of papyrus
* providing information on the eclipse repository
* providing a (old) mail (in French sorry for the English readers) that explains the methodology above on the RT-MAPS specific example.

## Transfer to last version of the platform

* In order to be part of the Papyrus platform, the RobotML generators would have to follow the following coding standards: http://wiki.eclipse.org/Papyrus/Code_Standards
* To check automatically that your plug-ins respect the papyrus code standards:
Checkout the junit test plug-in from the papyrus svn reposiotry. This plugin is located in: 
http://dev.eclipse.org/svnroot/modeling/org.eclipse.mdt.papyrus/branches/0.9.X/tests/junit/plugins/developer/org.eclipse.papyrus.bundles.tests. This plug-in has to be put in the same workspace than your development plug-ins.<br/>To run the junit test, use the appropriate eclipse menu (Run as > Junit plug-in test)

## Information provided in last Nicolas Dulac mail (french one)

De : proteus-wp2-general-bounces@dassault3.ddo.net [proteus-wp2-general-bounces@dassault3.ddo.net] de la part de Nicolas DU LAC [nicolas.dulac@intempora.com]
Envoyé : jeudi 25 juillet 2013 19:02
À : proteus-wp2-general@dassault3.ddo.net
Objet : [Proteus-wp2-general] REFACTORING

Salut à tous les générateurs de générateurs de code (que vous êtes),
(sans parler du générateur de (« générateur de générateurs » de code))).

Pour information, et pour permettre la publication de notre œuvre commune en tant que projet Papyrus officiel (et accessoirement pour régler son compte à l’issue traitant du sujet), je vous annonce que le projet de queries communes que nous connaissons bien a été dupliqué sur le git pour changer de nom :

Le futur ex « org.eclipse.robotml.generators.acceleo » se trouve maintenant aussi dans « org.eclipse.papyrus.robotml.generators.common ».

(les deux dans le même répertoire /plugins/generators/acceleo).

Le générateur RTMaps a aussi changé de nom et dépend du nouveau projet comme org.eclipse.papyrus.etc.

 Il existe aussi une copie de tout ce bazar dans le répertoire robotml-kepler à la différence... que c’est pour Eclipse Kepler.

Donc si jamais vous avez encore des tas de fonctions qui changent la vie à commiter dans ce fameux projet commun, n’hésitez pas à les commiter DANS LES 4 REPERTOIRES différents du projet commun en question.

Ou bien à défaut, si vous manquez comme moi de courage, prioritairement dans robotml-kepler/generators/common/org.eclipse.papyrus.machinchose.

Mais cela implique d’avoir migré vos générateurs sous Kepler et changé la dépendance au projet commun...

Bref, si vous avez des questions, n’hésitez pas.

A+,
Nicolas.

-----------------------------------------

INTEMPORA S.A.
2, place Jules Gévelot
FR-92 130 Issy les Moulineaux
tel.   +33 1 41 90 08 49
Description : logo Intempora
www.intempora.com

