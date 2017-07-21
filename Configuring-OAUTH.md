Helpy supports Omniauth login meaning you can allow your support users to sign in with a single click via any Omniauth provider.  Setting this up varies per provider, but the set up within Helpy involves adding some configuration to the settings.yml file and restarting your server.

Each provider will supply you with two things- an ID and a SECRET.  Take these and add them to your settings file:

```
omniauth:
  providers:
    github:
      id: e059de7a11e01b25d48e
      secret: 3083f75f2aa69a69ec8e0f14f3211dde4114d93c
#    twitter:
#      id: 
#      secret: 
#    google_oauth2:
#      id: 
#      secret: 
```

In this example, I have decided to allow logins through Github.  I uncommented the lines in my settings.yml file for Github and provided the id and secret provided by Github (don't worry, these are not real keys!).  You should not share your keys for any reason!

**Provider Setup**

To get the ID and Secret referenced above, you will need to sign up with each unique provider and provide some basic information about your app.  Each provider varies slightly. As an example, we will take a look at Github:


The most important thing to complete here is the "Authorization callback URL".  This is where the user will be redirected to after they have been successfully authorized.  Go ahead and enter the main URL for your support site.
```
http://support.yourdomain.com/
```