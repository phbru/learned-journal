Conference recap : if they don't want the email, don't send it

# The Permission Economy
- *9:30*
- Geoffry Blank
- Recap:
	- Law + attitude des destinataires = gens ne recoivent pas
	- Il faut la permission, confiance pour reach
	- Campaign : are we earning permission or spending it
	- Not bigger. Better
## CyberImpact
- 250M emails/month

## Reach
Avant : volume = reach

#### 2024 (inbox defense itself)
* Gmail yahoo : bulk send rules
* Better span, mandatory on-click, unsub, auth
* 1/4 sender problème

## Framework for permission economy
Doit  etre suivi dans l'ordre
1. Access
	1. protection par les logiciel de reception (spam)
2. Attention
3. Trust
	1. next time: will they want to read
		1. not unsubed
		
## Proof
### Canada Luggage Depo
* Ciblé et personnalisé par personne

## Mindset
- Stop checking volume sent, look at engagement
	- drop the people that don't chose you
-


# Panel

-  New DKIM(2) and DMARC 
- Google .. some change
	- SPF not much useful anymore
	- IPs are not looked at a lot anymore
	- Domain has the reputation now
- SpamTrap
	- Checks domain, not template
- AI (bots) open emails 
	- Bot detection is not AI related
	- GRoofPOint (vendor who opens to validate)
	- Opens is not good -> need new metrics
		- Previous year talk about api to detect what is what ?...
- Monitor DMARC 
		- DMARC is most important
			- Validation cannot be just a point. A trend monitoring is necessary
- Opens
	- implicit, explicit consent
		- Peaufiner la liste
		- 97% of email revenue came from small portion
	- Identifier les changements dans les domaines sur la liste (following the domains in the list)
		- Does MX changed



# Tuneable Infrastructure
*Tom Haris*
*Kumo*
tom@KumoMTA.com



Email has growth every year
## MTA
[GitHub - KumoCorp/kumomta: The first Open-Source high-performance MTA developed from the ground-up for high-volume email sending environments. · GitHub](https://github.com/KumoCorp/kumomta) 

MTA = Mail Transfer Agent
```

Your Application ->  MTA ->  Internet (SMTP) ->  Recipient MTA -> Mailbox

```

 
### Saas platform
- Sendgrid, Mailgun
- They have to be generic
### Break Point with SaaS
- 1M/month  -> not enough control


## Controllability
- Speed
- Retry

## Backups
- FIrst televery email (if it doesnt reach in 1 sec) -> sms (if doesnt reach) -> print
	- (automatically)

## Regionality
- Control how message is received based on other conditions
- Horaire d'envoi en fonction du pays/timezone
	- Norway, Japan -> très sévère

## Contrôle de liste ...
- Serait important d'avoir les listes de clients pour mieux contrôler à qui on envoie pour quel besoin
	- Veulent-ils qu'on les conseille à ce sujet

## Reputation entre les clients
- Enjeux Octav ? Si le domaine d'un client n'est pas connu ?..

## Fees
- Cost of SasS vs MTA
	- Around 120M/month

# Email Myth Busting
*LB Blair*
*SendPost (ESP)*


- Conclusion : on peut pas mal mettre n'importe quoi dans un email...
- Hotmail/Outlook sont les plus sensibles au contenu du email

## Number of Images
- Pas d'impact...
## Images missing alt txt
- Pas d'impact (sending reputation matters more)
## External link
Veut dire que le lien n'est pas du même domaine que le email envoyé
- pas d'importance

## Autre
- semblerait les spikes de volume causent des problèmes

# 5 ways to sky rock engagement
*Lindsay*

## What to measure
- Click through rate
- Click to conversion rate
- Revenue per email
- Total conversions

## Transactional emails
- mfa, notifications, ...

## Personalization
- Always better

## Dark mode
- Some ESPs tell


# Leveraging Internal Data to Drive Email Success
Deliverability
*Laura Atkin*
## Email Metrics
- Sometimes filters do mess up
	- IF it recovers after a day, it happens
	- We watch for repetition of discrepancy 

## Opens
- Représente une interaction humaine : de moins en moins vrai avec les années
	- Apple tend to open mails at midnight
- Quand Apple a commencé à open les emails, dans les dashboard : open-rate a augmenté drastiquement
- Open = s'est rendu dans la boîte

- Pour un dashboard : n'a pas d'importance -> on veut juste voir les changements

- Opens and click comes before delivered

## Clicks
- Clicks have increased a lot

## Domain classification
- On devrait s'intéresser plus aux domaines vers lesquels on envoie
- On peut ajuster les envoi par domaine
	- **ça serait important de pouvoir mettre des domaines en pause**

# Discussion avec Laura Atkin
- Opens are mainly triggered by bots
- If we check the provenance of the "opens", we can at least use this to know if we've reach the mailbox for real
- Providers sometimes temper with the opens
- Clicks are starting to have the same problems
- Even not getting an open doesn't mean an email was not open
	- Sometimes
- Click : la page d'arrivée devrait valider que la personne a un comportement humain
- 

# Other notes
- email = internet Id
- SNapChat
- Cassel privacy?...
	- Bill c36
- KPI
- Mailbox Provider
- Transaction vs promotional emails
- Comment fonctionne le unsub dans les mail provider

- ESP vs SasS 
- Discussion avec CyberImpact
	- REfuse plein de domaines (gmail, outlook, ...)
	- Screen tout ceux qui entrent
	- On un mta