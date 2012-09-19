**Goal of the table is to summarise what is the status of the development for each partner of the project.**

It is for the time being using the french language due to the french natur eof the project providing resources to the development.

***

<table width="800" cellspacing="1" cellpadding="1" border="1">
    <caption>R&eacute;sum&eacute; des t&acirc;ches par partenaires</caption>
    <tbody>
        <tr>
            <td rowspan="2" bordercolor="#ffffff">&nbsp;</td>
            <td colspan="2" style="text-align: center">Architecture</td>
            <td colspan="2">Comportement</td>
            <td rowspan="2">Retours RobotML</td>
        </tr>
        <tr>
            <td>lecture mod&egrave;le</td>
            <td>g&eacute;n&eacute;ration</td>
            <td>lecture</td>
            <td>g&eacute;n&eacute;ration</td>
        </tr>
        <tr>
            <td>Dassault aviation (Athena/DEVS)</td>
            <td>
            <p>ok pour ATK<span style="color: rgb(0, 0, 255);"><br />
            </span></p>
            <p>d&eacute;ploiement du mod&egrave;le ATK &agrave; faire</p>
            <p>mise en place du mod&egrave;le pegase &agrave; faire</p>
            </td>
            <td>
            <p><strong>Athena</strong></p>
            <p>- liens entre composants ne marche pas</p>
            <p>- mod&eacute;lisation du lien @</p>
            <p><strong>Ath&eacute;na-&gt;VLE</strong></p>
            <p>en cours</p>
            </td>
            <td>
            <p>&nbsp;ok pour les FSM</p>
            <p>en cours pour ALF (utilisation du module &eacute;crit par TRT)</p>
            </td>
            <td>
            <p><strong>Ath&eacute;na</strong></p>
            <p>fsm : quasi</p>
            <p>- Manque gestion de la garde sur la transition.</p>
            <p>&nbsp;</p>
            <p>algo : quasi</p>
            <p>- &eacute;diteur alf ne fonctionne pas</p>
            <p>- la g&eacute;n&eacute;ration &agrave; partir de alf a priori fonctionne donc il reste &agrave; l'utiliser pour ath&eacute;na</p>
            <p>- la notion de ports inout avait &eacute;t&eacute; supprim&eacute;e. A priori, elle m&eacute;rite d'&ecirc;tre r&eacute;introduite pour &eacute;viter des conventions de nommage ridicules</p>
            <p><strong>Ath&eacute;na-&gt;VLE</strong></p>
            <p>- en cours, fichier de configuration .vpz &agrave; &eacute;diter pour avoir un aper&ccedil;u du r&eacute;sultat.</p>
            </td>
            <td>
            <p>demande sur des convention de nommage &lt;- NOK</p>
            <p>demande sur de la doc des evts&lt;-OK</p>
            <p>demande sur la possibilit&eacute; d'introduire plus d'une op&eacute;ration sur un &eacute;tat (pb de la liste d'arguments)</p>
            </td>
        </tr>
        <tr>
            <td>Effidence (ARROCAM)</td>
            <td>&nbsp;ok</td>
            <td>&nbsp;ok</td>
            <td>&nbsp;ok</td>
            <td>&nbsp;nok</td>
            <td>
            <p>&nbsp;fourniture de qques conventions</p>
            <p>V&eacute;rifier si elles sont encore valides au vu des demandes Dassault</p>
            </td>
        </tr>
        <tr>
            <td>Inria (Cycab-Tk)</td>
            <td>&nbsp;</td>
            <td>&nbsp;</td>
            <td>&nbsp;</td>
            <td>&nbsp;</td>
            <td>&nbsp;</td>
        </tr>
        <tr>
            <td>Greyc (Morse)</td>
            <td>&nbsp;</td>
            <td>&nbsp;</td>
            <td>&nbsp;</td>
            <td>&nbsp;</td>
            <td>&nbsp;</td>
        </tr>
        <tr>
            <td>Gostai (URBI)</td>
            <td>&nbsp;quasi ok</td>
            <td>&nbsp;quasi ok</td>
            <td>&nbsp;ok</td>
            <td>
            <p>state machine: quasi ok</p>
            <p>algo : nok</p>
            </td>
            <td>&nbsp;</td>
        </tr>
        <tr>
            <td>Intempora (RT-MAPS)</td>
            <td>&nbsp;</td>
            <td>&nbsp;</td>
            <td>&nbsp;</td>
            <td>&nbsp;</td>
            <td>&nbsp;</td>
        </tr>
        <tr>
            <td>Lip6 (OROCOS)</td>
            <td>&nbsp;</td>
            <td>&nbsp;</td>
            <td>&nbsp;</td>
            <td>&nbsp;</td>
            <td>&nbsp;</td>
        </tr>
    </tbody>
</table>

Intempora
* Architecture: 
   * objectif is to generate RT-MAPS components connectors to ROS and sensors / actuators - end of october
* FSM / Algo externes: not done for the time being. Intempora considers that work to be done should be done in to RT-MAPS.
   * 
   * analyse à faire et état des lieux pour le programme d edéveloppement
   * proto d'un composant RTMAPS qui pourrait servir pour générer la machine à état
   * 

LIP6
* Architecture : tout marche a priori chez Jean-Loup (il manque la gestion des composants composites)
* FSM : génération de code mais pas de test chez Jean-Loup (rendez vous est à prendre)
* Algos externes : appels de fonction C++ derrière une opaque behaviour
* Revoit avec Cyril pour le challenge jeune et l'utilisation de orocos comme cible possible

ARROCAM
* Architecture 
  * utilise maintenant les stéréotypes robotML
  * il manque les spécialisations en terme de senseurs et actuateurs
  * Sébastien propose les interfaces
* Test : a traité le pb 4 et des soucis de noms identiques
* Algorithmes externes : 
  * test sur openCV
  * préfère l'appel par librairie statique 
  * voir les interfaces ROS sur les librairies ??? pour montage des modules dans robotML ... Regarde sur le Vipalab si cela est possible.

INRIA
* Pas grand chose à dire
* Idem Sébastien sur les modules senseurs et actuateurs
* Problème sur un manque d'information sur le déploiement afin de voir (première étape définir les interfaces des composants externes)
* Amaury va faire les composants externes (On parle en fait de la notion de wrapper et donc dans robotML possibilité de décrire la notion de wrapper)

Report du travail ALF pour la semaine prochaine
Proposition 
* 