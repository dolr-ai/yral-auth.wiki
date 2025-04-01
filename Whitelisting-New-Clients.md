# Whitelisting New Clients

Update https://github.com/yral-dapp/yral-auth-v2/blob/main/src/oauth/client_validation.rs#L87

Ensure you have rust setup locally

update `CLIENT_ID` here: https://github.com/yral-dapp/yral-auth-v2/blob/main/jwt-gen.sh#L4

Ensure that `CLIENT_JWT_ED_PEM` is present in `.env` (and matches the one in production)

Run `./jwt-gen.sh`