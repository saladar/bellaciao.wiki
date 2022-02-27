# bella-ciao
## Getting started
Origin repo: https://github.com/saladar/NoWarDDoS This repository is for kubernetes deployment. All configs working under kubernetes cluster on DO hosting.

Please register your account on Digital Ocean cloud https://www.digitalocean.com/

Create kubernetes cluster in control panel

<img width="1162" alt="Screenshot 2022-02-28 at 00 10 33" src="https://user-images.githubusercontent.com/23210503/155902033-d4f906c1-cbad-464b-bda9-8416b87bd455.png">
Download kubernetes config.

Install doctl: https://docs.digitalocean.com/reference/doctl/how-to/install/

Execute in terminal: 
doctl kubernetes cluster kubeconfig save **868163e1-f331-264565-bf5e-f6874b82267355b6 ** ( change it )

Request limit for node pool on maximum nodes. (19 nodes for start)

configure your machine to work with cluster