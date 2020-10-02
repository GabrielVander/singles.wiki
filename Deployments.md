To deploy our application we chose to use [Netlify](https://app.netlify.com/). That being said we currently have **two** continuous deployments:

* [Production server](https://singles-app.netlify.app/) which deploys from _master_
* [Development server](https://singles-app-dev.netlify.app/) which deploys from _develop_

Please note that we have _Deploy Previews_ enabled on both servers. That means that any Pull Requests made to any of the aforementioned branches will have a deployed preview, mitigating the necessity of a local run.