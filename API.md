# API - PredvolebniPruzkumy.cz
## Version 0.1
The API is read-only. It accepts GET and POST requests. API returns JSON file.
### Usage
The general pattern of API URLs is
`http://predvolebnipruzkumy.cz/api/v0.1/<data-collection>/?<parameters>`
#### Available data collections
* choices
* data
* polls
* pollsters
* questions
* topics
##### Choices
Examples: 
`http://predvolebnipruzkumy.cz/api/v0.1/choices/` returns all the available results
`http://predvolebnipruzkumy.cz/api/v0.1/choices/?abbreviation=Piráti` returns filtered results
###### Filterable fields
_id_
_abbreviation_
##### Data
Examples:
`http://predvolebnipruzkumy.cz/api/v0.1/data/` returns all the available data (warning: big file)
`http://predvolebnipruzkumy.cz/api/v0.1/data/?topic_id=model-psp&pollster_id=cvvm&since=2014-01-01` returns all data from pollster CVVM on models of PSP since 2014-01-01
`http://predvolebnipruzkumy.cz/api/v0.1/data/?topic_id=model-psp&choice_id=pirati&since=2014-01-01&until=2014-07-01` returns all data from all pollsters on party Piráti from models of PSP since 2014-01-01 until 2014-07-01
###### Filterable fields
_question_identifier_
_poll_identifier_
_pollster_id_
_topic_id_
_choice_id_
_since_
_until_