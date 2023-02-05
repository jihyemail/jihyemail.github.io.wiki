Welcome to the jihyemail.github.io wiki!

# TODO

- [ ] integrated account
- [ ] DKIM management with API and WebUI
- [ ] SPF Check
- [ ] DNS Check (dkim,spf,dmarc,mx,etc)



# Integration APIs

- `GET /api/account/mail/?username=test@example.com` : Find account by username (used for mailbox)
   RESPONSE: `mailbox_id`
- `POST /api/account/mail/-/authenticate?username=test@example.com` : Find authenticated account by credential (used for smtp authentication)
   REQUEST: username, password, login type (LOGIN, PLAIN, CRAM-MD5)
   RESPONSE: `mailbox_id`
- `POST /api/account/mail/-/authenticate` : Administrator authentication by credentials
  REQUEST: username, password, credential (json)
  RESPONSE: success/failure, token(optional)


