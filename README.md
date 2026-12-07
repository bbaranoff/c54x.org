# Utiliser le PPA

Un téléphone GSM émulé qui passe un appel, sans radio. Il faut une Ubuntu 24.04 et Internet.

## 1. Installer

```
sudo add-apt-repository ppa:pl4ystore/ppa
sudo apt update
sudo apt install osmo-dsp
```

Moins de 200 Mo à télécharger.

## 2. Lancer

Terminal 1 :

```
sudo -s
interface && osmocon && pbx && dspcon
```

Au premier lancement, `dspcon` télécharge la ROM DSP (il faut Internet).

Terminal 2 :

```
sudo qosmocon
```

Terminal 3 :

```
sudo mobile
```

## 3. Appeler

Terminal 4 :

```
telnet 0 4247
show ms 1
call 1 600
```

`show ms 1` doit répondre « camped normally ».
`call 1 600` doit afficher « Call is answered », puis le son arrive.

## Arrêter

```
sudo interface stop
sudo osmocon stop
```

## Aller plus loin

- `sudo apt install osmo-all` : ajoute gr-gsm (capture radio).
- `apt source <paquet>` : récupère les sources.
