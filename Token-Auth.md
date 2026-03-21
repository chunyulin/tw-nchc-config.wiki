# Get a bearer token
- Install oidc agent on a AL8 worker: `yum install oidc-agent jq`
- Change to normal user and setup oidc: `eval $(oidc-agent)`. 
   This will create two oidc-agent processes, which keeps alive even logout. You can skip this on next login.
- Gen an account config: `oidc-gen --iss https://wlcg.cloud.cnaf.infn.it --scope max --flow=device  wlcg`
- Check the account config: `oidc-gen -l`
- Gen the token: ``export BEARER_TOKEN=`oidc-token wlcg` ``
- Check the token payload: `echo $BEARER_TOKEN | sed 's/.*\.\(.*\)\..*/\1==/' | base64 -d | jq`
- ARC rest sumission point will look into the BEARER_TOKEN. 

# Access dCache
```
AT=$(oidc-token wlcg)
DAVSROOT=https://se01.grid.nchc.org.tw:2880/
CAPATH="--capath /etc/grid-security/certificates"

davix-ls -l ${CAPATH} -H "Authorization: Bearer ${AT}" ${DAVSROOT}
davix-put   ${CAPATH} -H "Authorization: Bearer ${AT}" /tmp/aaa.img ${DAVSROOT}/foo
davix-get   ${CAPATH} -H "Authorization: Bearer ${AT}" ${DAVSROOT}/foo /tmp/x
davix-mkdir ${CAPATH} -H "Authorization: Bearer ${AT}" ${DAVSROOT}/temp
davix-rm    ${CAPATH} -H "Authorization: Bearer ${AT}" ${DAVSROOT}/temp
```

# Ref:
- https://wlcg-authz-wg.github.io/wlcg-authz-docs/token-based-authorization/