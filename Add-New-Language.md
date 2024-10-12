To add a new language proceed as follow:

### API
1. Add the new language [ISO 639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) to `LANGUAGES` setting in `api/src/config/env.config.ts`.
2. Create a new file *<ISO 639-1 code>.ts* in *src/lang* folder and add the translations in it.
3. Add your translations to *src/lang/i18n.ts*

### Backend
1. Add the new language [ISO 639-1 code](https://en.wikipedia.org/wiki/List_of_ISO_639-1_codes) and its label in *src/config/env.config.ts* in `LANGUAGES` constant.
2. Add the translations in *src/lang/\*.ts*.

### Frontend
Add the translations in *src/lang/\*.ts*.
