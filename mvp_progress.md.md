# MVP: Progress

The service is now working (https://jes8u0qin8.execute-api.eu-central-1.amazonaws.com/Prod/).

There are some things to consider/fix:

* The Lambda API Gateway is not specified with a catch all path variable (https://aws.amazon.com/de/blogs/aws/api-gateway-update-new-features-simplify-api-development/). At the moment only the root request works and no request to the collections is supported which renders the service quite useless ATM. This needs to be fixed and I am investigating on how to fix this (minor?) routing problem.
  A call to a sub path gives a "Missing Authentication Token" error. I think it is because the sub path is not handled by the function...
* If I tunnel all (standard) request headers to the Navision Service the service responds with a 404. I need to investigate why the Navision service behaves like that and which HTTP header is causing the 404.
* When the Navision service gets invoked from AWS I get a certificate error (RemoteCertificateNameMismatch). I have disabled the certificate check, but this needs to be fixed before going live.
* For a stable route domain naming register your own API Gateway with a custom domain to have more control over the domain/URL.
* At the moment EVERY call to the Navision service works. This has to be tuned down and maybe even whitelisted.