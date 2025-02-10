# ORG. Organisation management process model

![**ORG. Organisation management** process model](https://github.com/Show-your-Heart/ShowYourHeart-docs/blob/main/Process/ProcessORG.svg?)
[Edit model in draw.io](https://app.diagrams.net/#HShow-your-Heart%2FShowYourHeart-docs%2Fmain%2FProcess%2FProcessORG.svg)

List of activities in the process
* [ORG.01. ESG accountant attempts to register and requests using method](#org01-esg-accountant-attempts-to-register-and-requests-using-method)
* [ORG.02. Network admin evaluates request for using method](#org02-network-admin-evaluates-request-for-using-method)
* [ORG.03. Network admin rejects accepted request for using method](#org03-network-admin-rejects-accepted-request-for-using-method)
* [ORG.04. Network admin accepts rejected request for using method](#org04-network-admin-accepts-rejected-request-for-using-method)
* [ORG.05. User, ESG accountant or Network admin request to unregister an organisation](#org05-user-esg-accountant-or-network-admin-request-to-unregister-an-organisation)

***

## ORG.01. ESG accountant attempts to register and requests using method

* Interaction with the interface
  * The [[User|roles#user]] arrives at the login page and clicks on "Not registered yet? Register here" (see [Login](#login) prototype).
  * The [[User|roles#user]] fills in the registration form requesting basic organisational data (see [Organisation registration](#organisation-registration) prototype). 
  * The [[User|roles#user]] also requests support for applying a given set of ESG accounting methods. 
  * The tool should only present the methods offered by networks that accept this type of organisation (based on geographical scope, legal entity type, and sector).
* After submitting the request, the tool processes it and presents either a confirmation (see [Confirmation](#confirmation) prototype) or an error message (see [Error](#error) prototype). The tool reaction consists of:
  * The tool stores the organisational data in the table ORGANISATION (previously named ENTITIES).
  * The tool sets the state of the organisation to "OrganisationRegistrationRequested".
  * The tool creates a user with the role [[User|roles#user]], using the available data; e.g. Contact first name, Contact last name, Telephone, Email. The table is named USER.
  * The tool stores each request to use a method in the table METHOD_REQUEST (previously named ENTITY_MODULE), and it will be available for the corresponding [[ Network admin | roles#network-admin ]] to evaluate (i.e. the admin of the network that offers this method).
  * The tool sets the state of the method application request to "MethodApplicationRequested".
  * The tool sends an email to the [[User|roles#user]], using the "Registration request" [[email template|ema.-email-template-management]].
  * The tool sends an email to each [[Network admin|roles#network-admin]] that offers a method requested by the [[User|roles#user]], using the "Method request" [[email template|ema.-email-template-management]]. 

**Notes**
* In Show your Heart v1 (the current version), after the initial registration, the ESG accountant can access the organisational records and add more data (see [Additional registration data](#additional-registration-data) snapshot). In the new version v2 (the one we are developing now), this is not the case. Such additional information will be part of an ESG accounting method with one single-stakeholder survey, offered continuously throughout the year (not via campaigns) by the network to their members.


**New information provided in this activity**
Field | Description
-- | --
Name | The full name of the organisation
VAT number | The fiscal identifier of an organisation; in Spanish this is referred to as CIF or NIF
Contact first name | Name of the ESG accountant
Contact last name | Last name(s) of the ESG accountant
Telephone | The phone number of the organisation. Ideally one through which the ESG accountant can be reached.
Email | The email address of the organisation. Ideally one through which the ESG accountant can be reached, since the tool will send emails to that address.
Website | The URL to the organisation’s website
Country | The country where the organisation is estabished
Region | The administrative region the organisation belongs to. In Spain, this is referred to as Autonomous community.
City | The city the organisation belongs to.
Primary legal entity type | The primary legal entity type is a generalisation that is later refined in the secondary one (e.g. cooperative, limited society, foundation, etc.).
Secondary legal entity type | A more refined legal entity type. A taxonomy of available legal entity types according to the law ruling the country where the organisation operates.
Social initiative |  $\textcolor{green}{\textbf{Not sure what this is, see comment in prototype}}$
Method | The ESG accounting methods that the organisation intends to apply.
Networks | The solidarity economy networks that the organisation belongs to.
Public results | Whether the organisation would like to have their ESG accounting results published online and available for the general public.  $\textcolor{green}{\textbf{Too early? See comment in prototype.}}$
Agreement with terms and conditions | The user accepts the terms and conditions for using the tool.
State | The state of the organisation’s registration record.


### Login
[View **Login** prototype in Figma](https://www.figma.com/design/jeP6IRfuCojcG2tK5iNL1V/Ense%C3%B1a-el-Corazon?node-id=407-1137&t=uA6BuzCQwxH9pRdw-4)
![**Login**](https://github.com/Show-your-Heart/ShowYourHeart-docs/blob/main/UI/00-Login.png?)

### Organisation registration
[View **Organisation registration** prototype in Figma](https://www.figma.com/design/jeP6IRfuCojcG2tK5iNL1V/Ense%C3%B1a-el-Corazon?node-id=251-763&t=czO6Wzozi2H58xM1-4)
![**Organisation registration**](https://github.com/Show-your-Heart/ShowYourHeart-docs/blob/main/UI/00-Registro.png?)

### Confirmation
[View **Confirmation** prototype in Figma](https://www.figma.com/design/jeP6IRfuCojcG2tK5iNL1V/Ense%C3%B1a-el-Corazon?node-id=251-861&t=27HKDDN9V4QD0xjW-4)
![**Confirmation**](https://github.com/Show-your-Heart/ShowYourHeart-docs/blob/main/UI/00-2-RegistroConfirmacion.png?)

### Error
[View **Error** prototype in Figma](https://www.figma.com/design/jeP6IRfuCojcG2tK5iNL1V/Ense%C3%B1a-el-Corazon?node-id=251-878&t=27HKDDN9V4QD0xjW-4)
![**Error**](https://github.com/Show-your-Heart/ShowYourHeart-docs/blob/main/UI/00-2-RegistroError.png?)

### Additional registration data
This screen from the version v1 is just here for information purposes. We do not have to implement it in v2.
![**Additional registration data**](https://github.com/Show-your-Heart/ShowYourHeart-docs/blob/main/UI/OLD-AdditionalRegistrationData.png?)



## ORG.02. Network admin evaluates request for using method


* The [[Network admin|roles#network-admin]] reads the list of pending requests to apply a method offered by their network. See [Review method application requests](#review-method-application-requests) prototype) $\textcolor{green}{\textbf{We need to design this prototype!}}$
* The [[Network admin|roles#network-admin]] can either accept or reject each request.
* The reaction of the tool is as follows:
  * The tool stores the decision.
  * If the decision is a rejection:
    * The tool sets the state of the method application request to "MethodApplicationRejected", in table METHOD_REQUEST (previously named ENTITY_MODULE).
    * The tool sends an email to the [[User|roles#user]] (or the [[ESG accountant|roles#esg-accountant]]), informing on the acceptance, using the "Registration rejection" [[email template|ema.-email-template-management]] 
  * If the decision is an acceptance:
    * The tool sets the state of the method application request state to "MethodApplicationAccepted", in table METHOD_REQUEST (previously named ENTITY_MODULE).
    * If it is the first time that one of the method application requests of the organisation has been accepted, then 
      * The tool sets the state of the organisation to "OrganisationRegistrationAccepted", in the table ORGANISATION (previously named ENTITIES).
      * The tool changes the role of the user to [[ESG accountant|roles#esg-accountant]].
    * The tool sends an email to the [[ESG accountant|roles#esg-accountant]], informing on the acceptance, using the "Registration acceptance" [[email template|ema.-email-template-management]]

### Review method application requests
The Figma prototypes for this activity are not designed yet. We include snapshots from the current versions of Show your Heart.
![**Review method application requests**](https://github.com/Show-your-Heart/ShowYourHeart-docs/blob/main/UI/OLD-ReviewMethodRequests.png?)



## ORG.03. Network admin rejects accepted request for using method

* The [[Network admin|roles#network-admin]] might want to reject a previously accepted request.
* Currently, in v1, this is done by navigating to the organisation record (Entitites), selecting the organisation, and clicking on the checkboxes listing the methods available for the organisation, to leave them checked. See [Accept rejected request](#accept-rejected-request) screenshot from version v1 but be aware that this interaction and prototypes still need to be designed in Figma.
* The tool then sets the state of the method application request to "MethodApplicationRejected", in table METHOD_REQUEST (previously named ENTITY_MODULE). 


### Accept rejected request
This screen from the version v1 is just here for information purposes. The corresponding Figma prototype for v2 still needs to be designed.
![**Accept rejected request**](https://github.com/Show-your-Heart/ShowYourHeart-docs/blob/main/UI/OLD-AcceptRejectedRequest.png?)


## ORG.04. Network admin accepts rejected request for using method

* The [[Network admin|roles#network-admin]] might want to accept a previously rejected request.
* The interaction is similar to that of [ORG.03. Network admin rejects accepted request for using method](#org03-network-admin-rejects-accepted-request-for-using-method). In this case, the checkboxes are unchecked.
* The tool then sets the state of the method application request to "MethodApplicationRejected", in table METHOD_REQUEST (previously named ENTITY_MODULE). 


## ORG.05. User, ESG accountant or Network admin request to unregister an organisation

An unregistered [[User|roles#user]] or an [[ESG accountant|roles#esg-accountant]] might want unregister their organisation. They cannot do this themselves, but can send a request.

Similarly, the [[Network admins|roles#network-admin]] can do the same (e.g. when they know that an organisation has ceased to exist.

The [[Superadmin|roles#superadmin]] should have a feature to set the state of the organisation to "OrganisationUnregistered". Unless GDPR forces us to do this, we will not delete the organisational data nor their ESG accounts.



