# Get a bearer token
- Install oidc agent on a AL8 worker: `yum install oidc-agent`
- Setup oidc: `eval $(oidc-agent)`. 
   This would create 2 oidc-agent process -- will keep alive when logout but did work after next login.
- Gen an account config: `oidc-gen --iss https://wlcg.cloud.cnaf.infn.it --scope max --flow=device  wlcg`
- Check the account config: `oidc-gen -l`
- Gen the token: `export BEARER_TOKEN=`oidc-token wlcg`
- ARC rest sumission point will look into the BEARER_TOKEN. 