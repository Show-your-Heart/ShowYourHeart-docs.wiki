# MET. ESG accounting method management

![**MET. ESG accounting method management** process model](https://github.com/Show-your-Heart/ShowYourHeart-docs/blob/main/Process/ProcessMET.svg?)
[Edit model in draw.io](https://app.diagrams.net/#HShow-your-Heart%2FShowYourHeart-docs%2Fmain%2FProcess%2FProcessMETsvg)

## Topic

The Governance Admin will maintain a taxonomy of ESG topics. 

An ESG Topic is a category that helps group indicators that relate to the same phenomenon. For instance, a topic named _"Environmental impact"_ could groups indicators concerning annual CO2 emissions, annual electricity consumption, and annual waste produced by the organisation. 

The tool will have a single, universal taxonomy of ESG topics, that is not dependent on the network.

**Attributes**
- **Id**. It is an identifier of the topic, just to later use it for reference and links within the database. The user is not
meant to edit this id.
- **Name**. The name of the topic. E.g. _“Environmental impact”_
- **Description**. Brief explanation of the topic.

**Comments**
- Ideally, we will be able to define a taxonomy before the migration of the Show your Heart database from V1 to V2.
- However, in order to make the migration easier, we could migrate the current _Blocks_ from V1 to _Topics_ in V2.

## Indicator

An indicator is the definition of a measure that a method requests an organisation to assess and report on during the ESG accounting. For instance, an indicator for the topic _"Diversity, equity and inclusion"_ could be the _"Gender pay gap"_. Indicators are composed of direct and indirect indicators. For instance,  _"Gender pay gap"_ is an indirect indicator, while the _"Average salary for men"_ and _"Average salary for women"_ are direct indicators.

**Attributes**
- **Id**. It is an identifier of the indicator, just to later use it for reference and links within the database. The user is
not meant to edit this id.
- **Name**. Name of the indicator. E.g. “Average salary for men”
- **Description**. A short description of the indicator
- **Datatype**. The data type of the values expected for this indicator. Enumerated options

| Data type (EN)  | Data type (ES) | Explanation |
| ------------- | ------------- | ------------- |
| Text short | Texto corto | A short string up to ??? characters |
| Text long | Content Cell | A long string up to ??? characters |
| Natural number | NA V1 | A positive whole number, including zero (e.g. 0, 1, 2, 3) |
| Integer number | Entero | A positive or negative number with no decimal, including zero (e.g. 0, 1, -1, 2, -2) |
| Integer gendered number| Género entero | An integer number that is asked for each gender: men, women, non-binary |
| Real number | Decimal | A positive or negative number that can include decimals, including zero (e.g. 0, -2.54, 1000.33) |
| Real gendered number| Género decimal | A real number that is asked for each gender: men, women, non-binary |
| Yes No | Sí/No | An enumerated datatype that consists of the values Yes or No; it can be rendered in the interface of the surveys as a radio button or a dropdown field. It should be translated to all languages |
| Range | Rango | ??????? |
| Weight | Peso | ??????? |
| Date | Fecha | A date dd/mm/yyyy; it can be rendered in the interface of the surveys as a calendar component |
| Document | Documento | A file that can be uploaded to the tool from the computer of the user |
| List multiple choice | Lista (selección múltiple) | aaaaaa |
| List radiobutton | Lista (radio) | aaaaaa |
| List dropdown | Lista (desplegable) | aaaaaa |
| Literal | Literal | ??????? |
| Sector | Sector | ??????? |
| Group of percentages | Grupo de porcentajes | ??????? |


- **PreUnit**. A unit that is placed as a prefix when displaying the value of this indicator. E.g. “C” as in a value of
“12.50” meant to be displayed as “C 12.50.” Other examples are “C”, “$”
- **PostUnit**. A unit that is placed as a suffix when displaying the value of this indicator. E.g. “Tons of CO2
equivalents” as in a value of “600” meant to be displayed as “600 Tons of CO2 equivalents”. Other examples
are “kg”, “m2”, “°C”, “days”, “MMBtu”, “points”, “KWh”

**Relationships**
- **primarytopic**. This shows which topic the indicator is related to most strongly. It is the category under which this indicator is grouped. When downloading results of an ESG account or a campaign, from one organisation or many, related to one method or several, the tool will offer the option of tructuring the indicators according to their primary topic. This relationship is mandatory.
- **secondarytopics**. This points to other topics the indicator is also considered related to. This helps when searching for indicators that are related to a category. This relationship is optional.

**Comments**
- In V1, the the terminology is "Question" and "Indicator". But in the new version V2, we refer to them as "Direct indicator" and "Indirect indicator"

## Section

Survey sections can be related to a topic, but it is not mandatory.

A section related to a topic can contain questions related or unrelated to that topic. In case the question is not related to the topic, we can show a small warning, but it is just merely informative.
 
