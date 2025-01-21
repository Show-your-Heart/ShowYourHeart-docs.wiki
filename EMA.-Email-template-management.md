# EMA. Email template management

This is a simple process that just consists of the definition of several templates used to send emails. Each template is the responsibility of either the [[Superadmin|roles#superadmin]] or the [[Network admin|roles#network-admin]].

## Email templates managed by the Superadmin

**Template** | **Description**
-- | --
Registration request | Email sent when a user attempts to register an organisation. See activity [ORG.01. ESG accountant attempts to register and requests using method](https://github.com/Show-your-Heart/ShowYourHeart-docs/wiki/ORG.-Organisation-management#org01-esg-accountant-attempts-to-register-and-requests-using-method).
Method request | Email sent to the Network admin when a [User](roles#user) or an [ESG accountant](roles#esg-accountant) request using one of the methods offered by their network. See activity [ORG.01. ESG accountant attempts to register and requests using method](https://github.com/Show-your-Heart/ShowYourHeart-docs/wiki/ORG.-Organisation-management#org01-esg-accountant-attempts-to-register-and-requests-using-method).
Password recovery | Email sent when a user has forgotten their password (see the [Login](https://github.com/Show-your-Heart/ShowYourHeart-docs/wiki/ORG.-Organisation-management#login) screen, link "Forgot your password?").

## Email templates managed by the Network admin

**Template** | **Description**
-- | --
Email signature | This template defines the email signature that is included at the bottom of each and every email sent on behalf of the network.
Registration acceptance | Email sent when the [Network admin](roles#network-admin) accepts the method application request placed by a [User](roles#user) or an [ESG accountant](roles#esg-accountant). See activity [ORG.01. ESG accountant attempts to register and requests using method](https://github.com/Show-your-Heart/ShowYourHeart-docs/wiki/ORG.-Organisation-management#org01-esg-accountant-attempts-to-register-and-requests-using-method).
Registration rejection | Email sent when the [Network admin](roles#network-admin) rejects the method application request placed by a [User](roles#user) or an [ESG accountant](roles#esg-accountant). See activity [ORG.01. ESG accountant attempts to register and requests using method](https://github.com/Show-your-Heart/ShowYourHeart-docs/wiki/ORG.-Organisation-management#org01-esg-accountant-attempts-to-register-and-requests-using-method).
Multiple stakeholder survey deployment | 

# Email configuration managed by the Network admin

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



