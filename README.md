# Tentativi server Oracle

Script che prova in continuo a creare un server gratuito Oracle Cloud (ARM Ampere A1, Always Free)
finché Oracle non ha posto disponibile ("Out of host capacity"). Quando il server è creato apre una
segnalazione (issue) e si disattiva.

Usa un utente Oracle dedicato con il solo permesso di creare server; la chiave è un segreto GitHub
(`OCI_PRIVATE_KEY`) e non compare mai nei registri.
