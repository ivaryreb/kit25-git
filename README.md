Minu Git kodutöö



See on minu Giti ja Dockeri harjutusprojekt.



Siin harjutasin commitimist, harude loomist, merge'i, merge-konfliktide lahendamist, rebase'i ja interaktiivset rebase'i.



Giti ülesanded



Lõin GitHubi avaliku repositooriumi kit25-git.



Lõin mitu haru ja tegin neis commit'e.



Ühendasin haru lisa-filmid põhiharuga.



Tekitasin ja lahendasin merge-konflikti harus merge-konflikti-parandus.



Harjutasin konflikti lahendamist rebase'i abil harus rebase-haru.



Kasutasin interaktiivset rebase'i commit'i sõnumi parandamiseks ja commit'ide ühendamiseks.



Lisasin tag'i v1.0.0 ja laadisin selle GitHubi üles.



Laadisin GitHubi üles ka muud harud peale main-i.



Ajalugu



Käsk git log --oneline --all --graph näitab commit'ide ajalugu ja harude liikumist.



Siia lisan käsu väljundi pärast kõigi muudatuste salvestamist:



ivary@Rebane UCRT64 \~/kit25-git (main)

$ git log --oneline --all --graph

\*   20d8ee0 (HEAD -> main, origin/main, merge-konflikti-parandus) Lahendatud merge konflikt

|\\

| \* d2cd7be Muudetud lemmikvärvi main harus

\* | bc9372f Muudetud lemmikvärvi teises harus

\* | 4297fa1 Lisatud konfliktifail

|/

| \* 1763f52 (origin/interaktiivne-rebase, interaktiivne-rebase) Lisatud lemmikjook

| \* 47d1769 Lisatud lemmiktoit

|/

\* afb58f4 (tag: v1.0.0, origin/rebase-haru, rebase-haru) Lisatud Counter Strike rebase harus

\* b0ab444 Lisatud DeltaForce main harus

\* ceb8b27 Lahendatud merge konflikt

\* 075b38a (konflikti-haru) Muudetud filmide pealkiri konflikti harus

\* 4d8d8e3 Muudetud filmide nimekirja pealkiri main harus

\* 0afe798 (lisa-filmid) Lisatud veel kaks lemmikfilmi

\* 090e683 Lisatud filmide nimekirja algus

\* 698fc70 Esimene commit: loodud README



Merge loob harude ühendamisel merge-commit'i, millel on kaks vanemcommit'i, ning graafikul on näha harude hargnemine ja ühinemine. Rebase paigutab haru commit'id uue aluse peale ümber, mistõttu ajalugu jääb tavaliselt sirgjoonelisem. Käsk git reflog näitab kohaliku hoidla HEAD-i ja harude viidete varasemaid liikumisi, sealhulgas tegevusi, mida tavaline git log ei pruugi enam näidata.



Docker



Täidan selle osa pärast Docker Desktopi paigaldamist ja käskude käivitamist.



Docker version 28.5.2, build ecc6942





docker run hello-world



Unable to find image 'hello-world:latest' locally

latest: Pulling from library/hello-world

4f55086f7dd0: Pull complete

Digest: sha256:d773b3043ff195081ca084bcc8fa6864d64eb87ae53025ef26286eb397ef89f9

Status: Downloaded newer image for hello-world:latest



Hello from Docker!

This message shows that your installation appears to be working correctly.



To generate this message, Docker took the following steps:

&#x20;1. The Docker client contacted the Docker daemon.

&#x20;2. The Docker daemon pulled the "hello-world" image from the Docker Hub.

&#x20;   (amd64)

&#x20;3. The Docker daemon created a new container from that image which runs the

&#x20;   executable that produces the output you are currently reading.

&#x20;4. The Docker daemon streamed that output to the Docker client, which sent it

&#x20;   to your terminal.



To try something more ambitious, you can run an Ubuntu container with:

&#x20;$ docker run -it ubuntu bash



Share images, automate workflows, and more with a free Docker ID:

&#x20;https://hub.docker.com/



For more examples and ideas, visit:

&#x20;https://docs.docker.com/get-started/

