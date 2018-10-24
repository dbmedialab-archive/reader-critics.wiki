> By default, React DOM escapes any values embedded in JSX before rendering them. Thus it ensures that you can never inject anything that’s not explicitly written in your application. Everything is converted to a string before being rendered. This helps prevent XSS (cross-site-scripting) attacks.
## Admin Panel
### Articles
* Search (input)
### source	validation on the front end:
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
### source	validation on the front end:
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
