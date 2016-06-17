# Table of Contents
1. [Possible frameworks](#possible-frameworks)
2. [Decision](#decision-pac4j)
3. [Include security to project](#setup-pac4j-for-play)

# Possible frameworks
## Authentication
### Play! Authenticate
   A common module for authentication under the PlayFramework 2.x versions  
   Web: https://joscha.github.io/play-authenticate  
   GitHub: https://github.com/joscha/play-authenticate  
   Getting started with samples: https://github.com/joscha/play-authenticate/blob/master/samples/java/Getting%20Started.md  
 

   Advantages:
   https://joscha.github.io/play-authenticate/#advantages


## Authorization 

### Deadbolt 2
   Web: http://deadbolt.ws  
   GitHub: https://github.com/schaloner/deadbolt-2  

## Both

### Play Frameworks integrated simple Secure module
   https://www.playframework.com/documentation/1.1/secure  
   https://www.playframework.com/documentation/2.2.x/JavaGuide4    

### PAC4J
   https://github.com/pac4j/play-pac4j


***
# Decision: Pac4J
Surprisingly Play!Framework does not offer a good java solution for authentication and authorisation out of the box. 
We decided to use this framework, because it was the best documented security framework from the list above. For password hashing we use the cryptographic hashing function **_bcrypt_**, because it is designed for password hashing (slow -> good against dictionary attacks). As alternative **_PBKDF2_** would also be a good choice.
Pac4J is a library that can be used for authorization and authentication. Pac4J also provides a module for the play framework.
In order to have a authentication, there is always a database needed!
In the example below dependency injection (using Google Guice) is used, because it is recommended to use it with pac4j.

# Setup pac4j for play
Add to build.sbt:
```sbt
def pac4j = "org.pac4j" % "play-pac4j" % "2.1.0"
def pac4j_http = "org.pac4j" % "pac4j-http" % "1.8.6"
def bcrypt = "org.mindrot" % "jbcrypt" % "0.3m"

libraryDependencies ++= Seq(
  ...
  bcrypt,
  pac4j,
  pac4j_http
  ... )

resolvers += "scalaz-bintray" at "http://dl.bintray.com/scalaz/releases"
```
BCrypt will be used in this example, but is not needed for pac4j. Also note that there a many modules for pac4j itself, but we are only using the http-module here.
    
## Add a custom authenticator
The module comes with some simple authenticators, but here we will define our own one. 
It will use a username and a password as login credentials:
```java
public class CustomUsernamePasswordAuthenticator implements UsernamePasswordAuthenticator {
   @Override
   public void validate(UsernamePasswordCredentials credentials) {
      if (credentials == null) {
         throw new RuntimeException("No credential");
      }
      String username = credentials.getUsername();
      String password = credentials.getPassword();

      User user = User.findByUsername(username);

      if (user == null)
         throwsException("user does not exist");
      if (!User.checkPassword(user.getPassword(), password))
         throwsException("wrong password");

      final HttpProfile profile = new HttpProfile();
      profile.setId(username);
      profile.addRole("ROLE_ADMIN");
      profile.setRemembered(true);
      credentials.setUserProfile(profile);
   }

   protected void throwsException(final String message) {
      throw new CredentialsException(message);
   }
}
```
Note that everybody gets the `ROLE_ADMIN` above. This is just for this small example.
## Create a user entity
The user will be a entity in our database, thus belongs the user class in the models package:
```java
@Entity
public class User extends Model {
   public final static Form<User> _form = Form.form(User.class);

   public static final Model.Finder<Long, User> find = new Model.Finder<>(User.class);

   @Id
   public Long id;

   @Constraints.MinLength(4)
   private String username;

   @Constraints.MinLength(8)
   private String password;

   private String firstname;
   private String lastname;

   private List<String> permissions;

   @Formats.DateTime(pattern = "yyyy-MM-dd HH:mm:ss")
   private Date lastLogin;

   ...

   public static boolean addNewUser(Form<User> form) {
      String username = form.data().get("username");
      String password = form.data().get("password");

      User user = find.where()
          .eq("username", username)
          .findUnique();

      if(user != null) return false;

      password = generatePwd(password);

      user = new User();

      user.username = username;
      user.password = password;
      user.lastLogin = new Date();

      user.save();
      return true;
   }

   public static User findByUsername(String username) {
      return User.find.where()
          .eq("username", username)
          .findUnique();
   }

   private static String generatePwd(String password) {
      return BCrypt.hashpw(password, BCrypt.gensalt());
   }

   public static boolean checkPassword(String hashed, String candidate) {
      return BCrypt.checkpw(candidate, hashed);
   }
}
```

## Setup the pac4j config
Setting up the configuration for pac4j is done by dependency injection. So we will define a module that will create `Config` for pac4j.
```java
public class SecurityModule extends AbstractModule {
   @Override
   protected void configure() {
      final FormClient client = new FormClient("/login", new CustomUsernamePasswordAuthenticator());
      client.setName("default");

      final Config config = new Config(client);
      config.addAuthorizer("custom", new RequireAnyRoleAuthorizer<>("ROLE_ADMIN"));
      config.setHttpActionAdapter(new DefaultHttpActionAdapter());
      bind(Config.class).toInstance(config);

      // set profile timeout to 2h instead of the 1h default
      PlayCacheStore store = new PlayCacheStore();
      store.setProfileTimeout(7200);
      config.setSessionStore(store);

      final CallbackController callbackController = new CallbackController();
      callbackController.setDefaultUrl("/");
      bind(CallbackController.class).toInstance(callbackController);

      // logout
      final ApplicationLogoutController logoutController = new ApplicationLogoutController();
      logoutController.setDefaultUrl("/");
      bind(ApplicationLogoutController.class).toInstance(logoutController);
   }
}
```
Note that the routes are set static here, what may not be the best for your app.
Don't forget to add the module in your `application.conf`.

In the example above, we are checking for the role `ROLE_ADMIN` with `RequireAnyRoleAuthorizer` class. Pac4J provides some more Authorizers, but you always can create your own.

The client and the authorizers get a name, which will be used in the controller later.

## Add authorization to your Controller
Your controller must extend `UserProfileController<CommonProfile>` instead of `Controller`.
```java
@RequiresAuthentication(clientName = "default", authorizerName = "custom")
public Result index(){
  CommonProfile profile = getUserProfile();
  return ok(views.html.index.render(getUserProfile(), form));
}
```
Note that the `clientName` and the `authorizerName` are defined in the `SecurityModule`.

## Adding routes for login
The last step is adding the routes for login and logout ...
Add to the routes file:
```
GET     /login                      @controllers.Application.loginForm
POST    /login                      @org.pac4j.play.CallbackController.callback
POST    /logout                     @org.pac4j.play.ApplicationLogoutController.logout
```
You will need a login form which is basically a text input field for the username and the password.
Also you may need a form for signing up.
***
