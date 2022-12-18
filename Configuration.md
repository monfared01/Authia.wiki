Edit `.env` file and `authia.config.json` to add your configuration.

## `authia.config.json`
>```
>{
>   "name": "Authia",
>   "email": {
>        "address": "XXXXX@XXXXX.XXX",
>        "host": "mail.XXXXX.XXX",
>        "port": 587,
>        "secure": false
>    },
>    "SMS": {
>        "sender": "XXXXXXXXXXXX"
>    }
>}
>```

## `.env`
>```
>PORT=5000
>DB_Name=XXXXX
>DB_PORT=27017
>JWT_PIN=XXXXX
>EMAIL_PASSWORD=XXXXX
>SMS_KEY=XXXXX
>LOG_PATH=.
>```
Authia uses [Kavenegar](https://kavenegar.com/) as SMS sender API, `SMS.sender` in `authia.config.json` and `SMS_KEY` in `.env` are configurations about it. SMS sender API is used for phone number verification, but if you you want to use Authia for other countries instead of Iran, you should change phone number validation of `src/utils/validator.ts` and if you want to change [Kavenegar](https://kavenegar.com/) you should change codes of `src/utils/sms.ts`. Other properties in `authia.config.json` & `.env` are crystal clear.