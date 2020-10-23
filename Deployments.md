~To deploy our application we chose to use [Netlify](https://app.netlify.com/). That being said we currently have **two** continuous deployments:~

* ~[Production server](https://singles-app.netlify.app/) which deploys from _master_~ **_Deprecated_**
* ~[Development server](https://singles-app-dev.netlify.app/) which deploys from _develop_~ **_Deprecated_**

We decided to switch from Netlify to [Firebase Hosting](https://firebase.google.com/docs/hosting) due to some issues with [React Router](https://reactrouter.com/web/guides/quick-start). Currently, we have **one** deployment that will mainly host our live site (production build) but can also be used for testing certain features if it needs be

***

### **The server can be accessed [here](https://singles-7aa8b.web.app/) or [here](https://singles-7aa8b.firebaseapp.com/)** (deploys from `master` but can also be deployed from any branch manually)

***

Please note that we have _Deploy Previews_ enabled on all servers. That means that any Pull Requests made to any of the aforementioned branches will have a deployed preview, mitigating the necessity of a local run.