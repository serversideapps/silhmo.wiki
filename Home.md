https://github.com/serversideapps/silhrecapmo

Play framework Scala sbt project using Silhouette authentication with reCaptcha and ReactiveMongo for persistance. Has file upload capability with GridFS storage. Intended as a fully featured web application seed.

based on:

https://github.com/mohiva/play-silhouette-seed

https://github.com/chrisnappin/play-recaptcha

https://github.com/ReactiveMongo/reactivemongo-demo-app

Due to Silhouette's Content Security Policy, you have to explicitly allow loading Google reCaptcha content in application.conf:

`contentSecurityPolicy = ${play.filters.headers.contentSecurityPolicy}" script-src 'self' clef.io cdnjs.cloudflare.com www.google.com www.gstatic.com;"`

`contentSecurityPolicy = ${play.filters.headers.contentSecurityPolicy}" frame-src clef.io www.google.com;"`