
Federated
Federated identity means separate organizations agree to trust each other’s authentication systems so users can access resources across domains with a single identity.
* Log in with one identity
* Access applications and services in differnt domains
* Without needing separate usernames and passwords for each system
Parts
* Identity Provider (IdP)
	* Authenticates the user
	* Issues security token or assertion
* Service Provider (SP) (or Relying party)
	* Hosts teh appication or servive
	* Trusts the IdP's authentication
	* Grants access based on the token
Common Protocols
* SAML (Security Assertion Markup Language)
* OAuth 2.0
* OpenID Connect (OIDC)
* WS-Federation (older enterprise setups)
Federation versus SSO (Single Sign-On)
* SSO: One login for multiple apps (usually within one orgatnization)
* Federation: SSO across differnt organizations or security domains
