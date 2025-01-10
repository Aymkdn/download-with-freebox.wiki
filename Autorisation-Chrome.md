# Afin que l'extension fonctionne dans Chrome  

Il faut autoriser Chrome à accéder à la Freebox, et pour cela il va falloir suivre ces étapes : 
1. Vous rendre sur <a href="https://mafreebox.freebox.fr" target="_blank">https://mafreebox.freebox.fr</a>  
2. Accepter le certificat en suivant ces étapes :   
   a) Cliquer sur **"Paramètres Avancées"**   
       ![image](https://github.com/user-attachments/assets/d65b1b9c-f09c-4c55-b64b-fcc06a166f99)   
   b) Cliquer sur **"continuer vers le site mafreebox.freebox.fr"**  
       ![image](https://github.com/user-attachments/assets/fd5b78af-0bda-4764-9e2b-c5d6624dc822)
3. Voilà, vous pouvez maintenant configurer l'extension afin qu'elle accède à votre Freebox.

## Pourquoi un tel message de sécurité ?  

Le certificat SSL de votre Freebox n'est pas public et du coup votre navigateur ne fait pas confiance à ce site, qui est pourtant le site officiel d'accès à votre Freebox !

Il n'y a donc aucun danger d'accepter le certificat SSL de votre Freebox. Sans ça, l'application ne pourra pas communiquer avec le site.