> By default, React DOM escapes any values embedded in JSX before rendering them. Thus it ensures that you can never inject anything that’s not explicitly written in your application. Everything is converted to a string before being rendered. This helps prevent XSS (cross-site-scripting) attacks.
## Admin Panel
### Articles
* Search (input)
### validation on the front end:
_No need to validate this input because nothing writes to the database, input is escaped  by React DOM._
1. src/admin/components/articles/ArticleFilter:
* onFilrerChange()
2. src/admin/components/articles/ArticleGriddle: 
* updateArticleList()
3. src/admin/actions/articles/ArticlesActions :
* getArticleList()
4. src/admin/service/Api :
* getArticleList()
5. src/admin/apiAdminCommunication :
* sendRequest()
### validation on the back end:
1. src/app/routes/admin/api/adminApiRoutes
2. src/app/routes/admin/api/articlesHandler :
* list()
3. src/app/service/article/ArticleService: 
* getRangeWithFBCount()
4. src/app/service/article/common/getRangeWithFBCount:
* function

### Users
* Name(input), Password(input), Email(input), Role
_1. Type of name, password and email is string._
_2. Min Lenght  of the name, password and email is 4 chars._
_3. Name, email, password, role is requared._
_4. Email is unique._
### validation on the front end:
_length >= 4_
1. src/admin/components/user/UserList :
* onCreate()
2. src/admin/components/user/UserRow :
* onEdit()
3. src/admin/components/modal/AddUserModalComponents:
updateInputValue(): 
* hasNameError(),
* hasEmailError(),
* hasPasswordError(),
* saveUser()
4. src/admin/actions/UserActions :
* saveUser()
5. src/admin/service/Api :
* saveUser()
6. src/admin/apiAdminCommunication :
* sendRequest()
### validation on the back end:
_name, email. password, role is required_
_email is unique, but on the front page we do not show message about error_
1. src/app/routes/admin/api/adminApiRoutes
2. src/app/routes/admin/api/userHandler :
* create()
3. src/app/service/article/userService :
* validateAndSave()
4. src/app/service/article/common/crud :
* validateAndSave():
* validateSchema()
* checkUniqueEmail()
* setPasswordHash()
* validateAndUpdate()
* validateSchemaUpdate()
* setPasswordHash()

### Websites
_Name(input), Hosts(input), Override email (input)._
_Type of name, host, email - is string._
_Min Length  of name, host, email is 4 chars._
_Max length  of name is 64 chars._
_EmailOverride is unique._
_EmailOverride is checked by custom pattern, decribed in Validator chapter._
### validation on the front end:
_type: string, _
_minLength : 4, maxLength: 64_
1. src/admin/components/user/WebsitesList :
* updateModalWindowData()
2. src/admin/components/modal/WebsiteModalComponent :
* onNewWebsiteSave()
* onUpdate()
3. src/admin/components/websites/modalParts/WebsiteName:
* onSubmit():
* isError():
* Validator => websiteName
* Validator => uniqueness
_type: 'string',_
_minLength: 4,_
1. src/admin/components/websites/modalParts/WebsiteHosts:
* onSubmit():
* checkExistingHosts()
* Validator => host
* Validator => uniqueness
CustomValidator
1. src/admin/components/websites/modalParts/emailOverride/
WebsiteOverrideSettings:
* onSubmit():
* getValidationError()
* checkValidation()
* Validator => userMail
* Validator => uniqueness
1. src/admin/actions/WebsitesActions : createWebsite()
2. src/admin/actions/WebsitesActions : updateWebsite()
3. src/admin/service/Api :
* createWebsite() => sendRequest()
* updateWebsite()  => sendRequest()
### validation on the back end:
_'hosts',_
_'chiefEditors'_
_'feedbackEmail', _
_'fallbackFeedbackEmail', _
_'escalationEmail' _
_=> must be an array_
_emails are checked with Custom Validator_
1. src/app/routes/admin/api/adminApiRoutes
2. src/app/routes/admin/api/websitesHandler :
* create()
* update()
4. src/app/services/website/WebsiteServise 
5. src/app/services/website/common/validateAndUpdate
* validateAndUpdate()
## Application
### Feedback, Enduser
Type of feedback, enduser name, enduser email is string.
Length  of feedback, enduser name, enduser email > 0.
### validation on the front end
_array [string] _
_length > 0_
Feedback
1. src/front/component/ArticleElement
* hasData()
2. src/front/feedback/FeedbackContainer
* hasData()
* sendFeedback()
3. src/front/apiCommunication
* postData() => sendData()
_email, name - string, length > 0 _
Enduser
1. src/front/feedback/FeedbackContainer
* isFormValid()
* postEnduserdata()
2. src/front/apiCommunication
* postData() => sendData()
### validation on the back end 
_data is object and _
_data['article'] exists_
1. src/app/routes/apiRoutes
2. src/app/routes/api/feedbackHandler
3. src/app/services/feedback/FeedbackService
4. src/app/services/feedback/common/validateAndSave
* validateSchema()
_data is object and , data['article'] exists_
_name and email - string_
1. src/app/routes/apiRoutes
2. src/app/routes/api/enduserHandler
3. src/app/services/feedback/FeedbackService
4. src/app/services/feedback/common/validateAndUpdateEnduser
*validateSchema()
*getEndUser()

## Validator
src/admin/services/Validation
src/base/validation
'schema-inspector'
### userName
type: 'string',
pattern: /^[a-zA-Z0-9-.\\/
_\s\u00C6\u00D8\u00C5\u00E6\
u00F8\u00E5]{1,50}$/
not used for User
### userType
type: 'string',
gte: 1,
lte: 3,
### userMail
type: 'string',

pattern 
/^[a-z0-9!#$%&'*+/=?^_`{|}~-]
+(?:\.[a-z0-9!#$%&'*+/
=?^_`{|}~-]+)*@(?:[a-z0-9]
(?:[a-z0-9-]*[a-z0-9])?\.)
+[a-z0-9](?:[a-z0-9-]*[a-z0-9])?$/i;
not used for User
used for override Emails
### websiteName
type: 'string',
minLength: 4,
maxLength: 64,
uniqueness
### Hosts
type: 'string',
minLength: 4,

pattern
'^([w]{3,3}\\.)?[a-zA-Z0-9-]{1,61}[a-zA-Z0-9]
(\\.[a-zA-Z]{2,5})?\\.[a-zA-Z]{2,}$'
not used



