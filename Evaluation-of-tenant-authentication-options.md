# Authentication for Cortex in SCS

Objective: Enable `remote_write` API calls from some tenant managed client (e. g. Prometheus). Only allow authenticated requests and pass some tenant identifier to Cortex.

## Via OpenStack Identity API (Keystone) - Validate using Keystone token validation endpoint

1. Some valid Keystone credentials have to be made available to the tenant managed infrastructure.

2. Some program/script has to use these credentials towards Keystone to obtain a token. Then this token has to be configured in the `remote_write` client as Bearer token.

3. The `remote_write` client makes calls to the Cortex "gateway" endpoint.

4. Some reverse proxy exposed at the Cortex "gateway" endpoint validates the token using the `/v3/auth/tokens` route of Identity API; Passes tenant identifier to Cortex backends.

## Via OpenStack Identity API (Keystone) - Decode JWT

**DISCOURAGED** according to [docs](https://docs.openstack.org/keystone/ussuri/admin/tokens-overview.html#jws-tokens). Given that, maybe extracting the tenant identifier is "safe enough"?

1. Some valid Keystone credentials have to be made available to the tenant managed infrastructure.

2. Some program/script has to use these credentials towards Keystone to obtain a JWT. Then this JWT has to be configured in the `remote_write` client as Bearer token.

3. The `remote_write` client makes calls to the Cortex "gateway" endpoint.

4. Some reverse proxy exposed at the Cortex "gateway" endpoint validates and parses the JWT using Keystone's public key; Passes tenant identifier to Cortex backends.