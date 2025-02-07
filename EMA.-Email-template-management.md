# EMA. Email template management

This is a simple process that just consists of the definition of several templates used to send emails. Each template is the responsibility of either the [[Superadmin|roles#superadmin]] or the [[Network admin|roles#network-admin]].


## Email templates managed by the Superadmin

**Template** | **Description**
-- | --
Registration request | Email sent when a user attempts to register an organisation. See activity [ORG.01. ESG accountant attempts to register and requests using method](https://github.com/Show-your-Heart/ShowYourHeart-docs/wiki/ORG.-Organisation-management#org01-esg-accountant-attempts-to-register-and-requests-using-method).
Method request | Email sent to the Network admin when a [User](roles#user) or an [ESG accountant](roles#esg-accountant) request using one of the methods offered by their network. See activity [ORG.01. ESG accountant attempts to register and requests using method](https://github.com/Show-your-Heart/ShowYourHeart-docs/wiki/ORG.-Organisation-management#org01-esg-accountant-attempts-to-register-and-requests-using-method).
Password recovery | Email sent when a user has forgotten their password (see the [Login](https://github.com/Show-your-Heart/ShowYourHeart-docs/wiki/ORG.-Organisation-management#login) screen, link "Forgot your password?").

## Email templates managed by the Network admin

### Generic for the network

**Template** | **Description**
-- | --
Email signature | This template defines the email signature that is included at the bottom of each and every email sent on behalf of the network.
Registration acceptance | Email sent when the [Network admin](roles#network-admin) accepts the method application request placed by a [User](roles#user) or an [ESG accountant](roles#esg-accountant). See activity [ORG.01. ESG accountant attempts to register and requests using method](https://github.com/Show-your-Heart/ShowYourHeart-docs/wiki/ORG.-Organisation-management#org01-esg-accountant-attempts-to-register-and-requests-using-method).
Registration rejection | Email sent when the [Network admin](roles#network-admin) rejects the method application request placed by a [User](roles#user) or an [ESG accountant](roles#esg-accountant). See activity [ORG.01. ESG accountant attempts to register and requests using method](https://github.com/Show-your-Heart/ShowYourHeart-docs/wiki/ORG.-Organisation-management#org01-esg-accountant-attempts-to-register-and-requests-using-method).

### Specific to the multiple-stakeholder surveys of the methods offered by the network 

**Template** | **Related to multiple-stakeholder surveys**
-- | --
Respuestas externas |  $\textcolor{green}{\textbf{What is this template for?}}$ Cuando una persona externa a la entidad ha rellenado el cuestionario externo, esto es la confirmación de la recepción de la respuesta. 
Asociativo |  $\textcolor{green}{\textbf{These six cannot be hard-coded, but will depend on}}$  $\textcolor{green}{\textbf{the multiple-stakeholder surveys defined by the ESG accounting method engineer}}$
Laboral | 
Profesional | 
Voluntario | 
Impacto comunitario personas | 
Impacto comunitario entidades | 
**Method specific templates** | **Related to multiple-stakeholder surveys**
ESG account data validation revision | $\textcolor{green}{\textbf{There will have to be one template per method offered by the network}}$
ESG account data validation closure | 
ESG account data validation acceptance | 
ESG account performance evaluation unsuccessful | 
ESG account performance evaluation approved | 
Sello | $\textcolor{green}{\textbf{What is this template for? Is it one of the earlier ones}}$ $\textcolor{green}{\textbf{(e.g. ESG account performance evaluation approved)}}$


### Email template management screen
The Figma prototypes for this activity are not designed yet. We include snapshots from the current versions of Show your Heart.
![**Review method application requests**](https://github.com/Show-your-Heart/ShowYourHeart-docs/blob/main/UI/OLD-EmailTemplates.png?)


## Email configuration managed by the Network admin

Field | Example
-- | --
Encoding | UTF-8
Host | smtp.pangea.org
Port | 587
Username | bsocial_xes
Password | password
Protocol auth | smtp
Protocol TLS | True
Info email sender | bsocial@xes.cat
Acceptance email sender | bsocial@xes.cat
Individual email sender | bsocial@xes.cat

### Email configuration screen
The Figma prototypes for this activity are not designed yet. We include snapshots from the current versions of Show your Heart.
![**Review method application requests**](https://github.com/Show-your-Heart/ShowYourHeart-docs/blob/main/UI/OLD-EmailServerManagement.png?)




