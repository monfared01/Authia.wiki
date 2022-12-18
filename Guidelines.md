First of all run MongoDB on your machine or use cloud form of that then do [configurations](https://github.com/monfared01/Authia/wiki/Configuration) then run 
>```
> npm i
>```
to install dependencies of Authia. if you want to use it in `development` mode, you should know that user verification in **sign up**, **sign in** and **recovery** doesn't work and chain keys send in in response to you. if you want to check the email sender or SMS sender in development mode you should run this command
>```
> NODE_ENV=production ts-node src/index.ts
>```
for other conditions run commands below.
## Development
>```
> npm run dev
>```
## Production
>```
> npm run build
> npm start
>```