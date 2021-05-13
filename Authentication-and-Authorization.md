This somewhat unique combination of Angular with a Spring back-end warrants an explanation of how the authentication and authorization are handled.  In this application, Spring Security is running the show, and the user session is managed by Spring Session with session key passed between front and back end via request headers.

## Authentication

On the back-end, Spring is configured for basic authentication.

`protected void configure(HttpSecurity http) throws Exception {`
	`http.httpBasic()`

On the front-end, and HttpInterceptor adds additional headers to each request to the back end.

`.set('X-Requested-With', 'XMLHttpRequest')`

`.set('X-Auth-Token', this.authService.getXAuthToken())`

During a login attempt, the front-end will pass an additional authorization header with username and password, and if authenticated, save the user details and authorization tokens for later requests.  One important question is *where* to save them to.  

During early development, user details and tokens were stored directly in the AuthService service class, but this was problematic.  Under some circumstances, the AuthService class would get reconstructed, and the front end would forget that it was already authenticated.  This could happen, for example, when visiting the collections page.  On initial visit following in application navigation, the URL is rewritten to collections and everything seems fine.  But if the user then reloads the page with the same collections URL, it would lead to the same route, but the AuthService class would get reconstructed.  To handle this undesirable result, storage of the user information was moved to local storage that the AuthService then references.  This preserves the authentication information even if the AuthService is recreated.

A remaining potential issue with the AuthService getting recreated is that it also has a Subject that can be subscribed to by any component that wants to be notified of user changes (new user login, user logout).  Does this Subject also need to be stored in local storage?  Can it be?  Or by simply having at least one subscriber, will it ensure that the AuthService will persist and not get recreated?  In addition, is additional work needed to ensure the authentication information stored in local storage is cleared out when the user leaves the application without using the logout link?  These questions remain open at the time of this writing.

## Authorization

There are three primary points where authorization is enforced.

### Back-End Services

In the SecurityConfig class, HttpSecurity is configured to protect all back-end services and ensure users have the proper authorization to call those services.

Once beyond paths that are set to permit all, access to services is secured by lines such as:

`.antMatchers("/**").hasRole("USER");`

This can be expanded to include additional roles and various paths.  However, note that front end paths are not being protected:

`.antMatchers("/collections*").permitAll()    // front end connections paths`

`.antMatchers("/movies*").permitAll()         // front end movies paths`

Protecting these front end paths is the job of the Angular application.

### Front-End Guards

Front end routes are protected using Angular guards.

`const routes: Routes = [`

`  { path: 'collections', component: CollectionListComponent, canActivate: [AuthGuard] },`

The AuthGuard checks with the front end AuthService to verify user has been authenticated, routing them to login if not.  Similarly, other guards will prevent access to routes for which the user does not have appropriate roles for.

### Front-End HttpInterceptor

The HttpInterceptor is in the app.module.ts class file.  This interceptor adds necessary auth headers to back-end requests, but it also looks for 401 unauthorized errors and redirects the user to the login page when those occur.  This normally only happens on a failed login attempt.