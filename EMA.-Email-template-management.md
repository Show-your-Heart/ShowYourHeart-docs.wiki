# EMA. Email template management

This is a simple process that just consists of the definition of several templates used to send emails. Each template is the responsibility of either the [[Superadmin|roles#superadmin]] or the [[Network admin|roles#network-admin]].


## Email templates managed by the Superadmin

**Template** | **Description**
-- | --
Registration request | Email sent when a [Visitor](roles#visitor) attempts to register an organisation. See activity [ORG.01. ESG accountant attempts to register and requests using method](https://github.com/Show-your-Heart/ShowYourHeart-docs/wiki/ORG.-Organisation-management#org01-esg-accountant-attempts-to-register-and-requests-using-method).
Method request | Email sent to the Network admin when a [Visitor](roles#visitor) or an [ESG accountant](roles#esg-accountant) request using one of the methods offered by their network. See activity [ORG.01. ESG accountant attempts to register and requests using method](https://github.com/Show-your-Heart/ShowYourHeart-docs/wiki/ORG.-Organisation-management#org01-esg-accountant-attempts-to-register-and-requests-using-method).
Password recovery | Email sent when a user has forgotten their password (see the [Login](https://github.com/Show-your-Heart/ShowYourHeart-docs/wiki/ORG.-Organisation-management#login) screen, link "Forgot your password?").

## Email templates managed by the Network admin

### Generic for the network

**Template** | **Description**
-- | --
Email signature | This template defines the email signature that is included at the bottom of each and every email sent on behalf of the network.
Registration acceptance | Email sent when the [Network admin](roles#network-admin) accepts the method application request placed by a [Visitor](roles#visitor) or an [ESG accountant](roles#esg-accountant). See activity [ORG.01. ESG accountant attempts to register and requests using method](https://github.com/Show-your-Heart/ShowYourHeart-docs/wiki/ORG.-Organisation-management#org01-esg-accountant-attempts-to-register-and-requests-using-method).
Registration rejection | Email sent when the [Network admin](roles#network-admin) rejects the method application request placed by a [User](roles#user) or an [ESG accountant](roles#esg-accountant). See activity [ORG.01. ESG accountant attempts to register and requests using method](https://github.com/Show-your-Heart/ShowYourHeart-docs/wiki/ORG.-Organisation-management#org01-esg-accountant-attempts-to-register-and-requests-using-method).

### Specific to the multiple-stakeholder surveys of the methods offered by the network 

These templates are only shown to the [[Network admin|roles#network-admin]] when they have created a method that includes multiple-stakeholder surveys.

**Template** | **Description**
-- | --
Acknowledgement of survey response | (_Respuestas externas_, in version V1) When a stakeholder has responded a survey sent to them, the tool send them an email using this template, acknowledging receipt of the response and thanking them for their participation. This template is used for any multiple-stakeholder survey (i.e. there is no need to define one per survey).
Invitation to <survey-name> survey | (_Asociativo, Laboral, Profesional, Voluntario, Impacto comunitario personas_, and _Impacto comunitario entidades_, in version V1). When a [[Network admin|roles#network-admin]] decides to invite a group of stakeholders to respond a multiple-stakeholder survey, then the tool sends them emails using these templates. These templates are dependent on the existence of such multiple-stakeholder surveys; not all ESG accounting methods have such surveys. For instance, the XES Social Balance has the folllowing suvrveys with their corresponding templates: _Asociativo, Laboral, Profesional, Voluntario_. As a result, these templates cannot be hard-coded in the tool, but be created on demand.


### Specific to the stages of the methods offered by the network 

**Template** | **Description**
-- | --
**Data validation stage** | All ESG accounting methods are expected to include the data validation stage, so this template is always necessary.
ESG account data validation revision | When a [Network admin](roles#network-admin) finds errors in the data of an ESG account, they can reopen it and ask the organisation to revise the data. Then the tool sends the ESG accountant an email using this template.
ESG account data validation closure | When a [Network admin](roles#network-admin) decides to close an ESG account after attempting to perform its data validation unsuccessfully, the tool sends the ESG accountant an email using this template. It is a way to close ESG accounts without considering their results valid; the organisations are not credited as having fulfilled the auditing (e.g. they do not receive a label) and their data is not considered in later aggregated reports.
ESG account data validation acceptance | When a [Network admin](roles#network-admin) considers that the data in an ESG account is valid, the tool sends the ESG accountant an email using this template. 
**Performance asessment stage** | Not all ESG accounting methods are expected to include the data validation stage, so these templates are conditional to the activation of that stage in a method offered by the network. 
ESG account performance evaluation unsuccessful | When the ESG performance of the organisation does not satisty the minimum requirements of the network (expressed by their scoring scheme and certification requirements, the tool sends the ESG accountant an email with this template.
ESG account performance evaluation approved | When the ESG performance of the organisation is good enough and satisfies the minimum requirements of the network (expressed by their scoring scheme and certification requirements, the tool sends the ESG accountant an email with this template.
Certification issuance | (_Sello_, in version V1) When the [Network admin](roles#network-admin) has generated the labels or any other document certifying that the organisation meets the minimum ESG performance requirements, the tool sends the ESG accountant an email with this template.



### Email template management screen
[View **Email template management screen** prototype in Figma](https://www.figma.com/design/jeP6IRfuCojcG2tK5iNL1V/Ense%C3%B1a-el-Corazon?node-id=584-698&t=Brkr4X9cAAoIE3tv-4)
![**Email template management**](https://github.com/Show-your-Heart/ShowYourHeart-docs/blob/main/UI/06-01-Email%20template%20list.png?)
There is actually a sequence of prototypes, showing the process of editing a template.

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




