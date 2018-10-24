> By default, React DOM escapes any values embedded in JSX before rendering them. Thus it ensures that you can never inject anything that’s not explicitly written in your application. Everything is converted to a string before being rendered. This helps prevent XSS (cross-site-scripting) attacks.
## Admin Panel
### Articles
* Search (input)
### validation on the front end:
No need to validate this input because nothing writes to the database, input is escaped  by React DOM.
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
1. Type of name, password and email is string.
2. Min Lenght  of the name, password and email is 4 chars.
3. Name, email, password, role is requared.
4. Email is unique.
### validation on the front end:
length >= 4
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
name, email. password, role is required
email is unique, but on the front page we do not show message about error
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
Name(input), Hosts(input), Override email (input).
Type of name, host, email - is string.
Min Length  of name, host, email is 4 chars.
Max length  of name is 64 chars.
EmailOverride is unique.
EmailOverride is checked by custom pattern, decribed in Validator chapter.
### validation on the front end:
type: string, 
minLength : 4, maxLength: 64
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
type: 'string',
minLength: 4,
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
'hosts',
'chiefEditors'
'feedbackEmail', 
'fallbackFeedbackEmail', 
'escalationEmail' 
=> must be an array
emails are checked with 
Custom Validator
1. src/app/routes/admin/api/adminApiRoutes
2. src/app/routes/admin/api/websitesHandler :
* create()
* update()
4. src/app/services/website/WebsiteServise 
5. src/app/services/website/common/validateAndUpdate
* validateAndUpdate()


