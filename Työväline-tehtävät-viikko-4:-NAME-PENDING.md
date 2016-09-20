# Working title Versionhallinta

Tällä viikolla tutustumme syvemmin



# [github]
Ensimmäisellä viikolla kloonasimme Git repositorion ja katselimme sen sisältämää koodia. Tällä viikolla perehdymme syvemmin gitiin ja Githubiin. Luo itsellesi ensin tunnus [Githubiin](https://github.com/) haluamallasi nimimerkillä. Jos sinulla on jo tunnus, kirjaudu sisään palveluun.

Jos et muista mikä Github on, sen voi kerrata ensimmäisen viikon tehtävästä **[git]**.


# [projekti]

Luo koneellesi kansio, johon tulee oma projektisi. Projektisi voi sisältää lähes mitä vain, esimerkiksi koodia, tekstiä, musiikkia tai jotain muuta. Luo kansioon tiedostoja ja hakemistoja jotka liittyvät projektiisi.

# [koodi-githubiin]

Luo seuraavaksi itsellesi repositorio sivulle. Keksi sille hauska nimi, ja [valitse sille lisenssi](https://help.github.com/articles/open-source-licensing/). [Kannattaa käyttää](http://www.pcworld.com/article/209891/10_reasons_open_source_is_good_for_business.html) avoimen lähdekoodin lisenssiä.

Siirrä seuraavaksi aiemmassa kohdassa luotu projektisi omaan github repositorioosi seuraamalla [Githubin ohjeita](https://help.github.com/articles/adding-an-existing-project-to-github-using-the-command-line/). Käytä repositorioita joka luotiin viikon alussa.

# [git-pull]

Mene Githubiin netissä, ja lisää kansioosi yksi tai useampi tiedosto. Sisällöllä ei ole väliä. Palaa nyt kansioon, missä projektisi on omalla koneellasi. Näkyykö tiedostoa?

Lataa puuttuvat tiedostot koneellesi `git pull`-komennolla.

# [github-fork]

Forkkaa [lapio-galleria-repositorio](https://github.com/Coolnesss/lapio-galleria). Forkkausohjeet löytyy [täältä](https://help.github.com/articles/fork-a-repo/).

[Kloonaa](https://help.github.com/articles/fork-a-repo/#step-2-create-a-local-clone-of-your-fork) vielä forkkisi koneellesi (niin kuin teit 1. viikon [[git]-tehtävässä](https://github.com/HY-TKTL/lapio2016/wiki/Työväline-tehtävät-viikko-1%3A-laitoksen-Ubuntu-ympäristö#git)).

# [omat-tiedot]

Lisää forkkiisi kansioon `profiles` uusi [JSON](https://en.wikipedia.org/wiki/JSON)-tiedosto. Nimeä se yksilöllisesti, esim. omalla nimelläsi tai käyttäjätunnuksellasi, tyyliin `nimimerkki.json`.

Ota mallia `template.json`-tiedostosta, ja vaihda `name`-, `picture`-, `ircnick`-, `description`- sekä `homepage`-kenttiin itseäsi vastaavat tiedot.

# [git-commit]

Kun olet valmis, committaa muutos versionhallintaan ja pushaa committi forkkisi master-branchiin ([ohjeet](https://help.github.com/articles/adding-a-file-to-a-repository-from-the-command-line/)).

Oikeasti master-branchiin ei yleensä kannata pushata jos aikoo tehdä muutoksista pull requestin.

# [github-pull-request]

Kun olet pushannut muutokset, voit tehdä [pull request](https://help.github.com/articles/about-pull-requests/).

Seuraa [ohjeita](https://help.github.com/articles/creating-a-pull-request/#creating-the-pull-request).

Kun olet tehnyt pull requestin, siinä olevat muutokset voidaan liittää alkuperäiseen lapio-galleria-repositorioon. Tämän voivat tehdä vain käyttäjät, joilla on push-oikeus repositorioon.

Kun pull requestisi on mergetty, profiilisi näkyy osoitteessa https://coolnesss.github.io/lapio-galleria/.
