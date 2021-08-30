Welcome to the SFDX CLI Security Best Practices wiki!

## Mitigating Session Hijacking

> Session Hijacking is a customer-focused attack where attackers try to steal information from using a client’s access to a web application. In our case, this application is Salesforce. When a client successfully authenticates with Salesforce, they receive a session token. The attacker tries to hijack the client’s session by obtaining their session token.
>
> _from: [help.salesforce.com](https://help.salesforce.com/s/articleView?id=sf.real_time_em_threat_session.htm&type=5)_
