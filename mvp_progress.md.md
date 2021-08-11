# MVP: Progress

The service is now [working](https://dwk7r85c2k.execute-api.eu-central-1.amazonaws.com/Prod/).

There are some things to consider/fix:

1. [x] The Lambda API Gateway is not specified with a [catch all path variable](https://aws.amazon.com/de/blogs/aws/api-gateway-update-new-features-simplify-api-development/). At the moment only the root request works and no request to the collections is supported which renders the service quite useless ATM. This needs to be fixed and I am investigating on how to fix this (minor?) routing problem.    
  A call to a sub path gives a "Missing Authentication Token" error. I think it is because the sub path is not handled by the function...    
  <br>**Solution**    
  The solution that works I've found on the following [web page](https://aws.amazon.com/de/blogs/developer/handling-arbitrary-http-requests-in-amazon-api-gateway/)    
  You need to create a special `/{proxy+}` resource which handles the requests to the "sub path".    
  The following [query](https://dwk7r85c2k.execute-api.eu-central-1.amazonaws.com/Prod/accounts?$top=10) now works    
  Now I have a new problem caused by the big result set that get's returned when not specifying a limit on the accounts resource (see #6)

2. [x] If I tunnel all (standard) request headers to the Navision Service the service responds with a 404. I need to investigate why the Navision service behaves like that and which HTTP header is causing the 404.     
   <br>**Solution**    
   This is fixed now. If the host name differs from the service host name Dynamics returns a 404 NOT FOUND.
   The host - if provided - get's replaced with the host name.

3. [x] When the Navision service gets invoked from AWS I get a certificate error (RemoteCertificateNameMismatch). I have disabled the certificate check, but this needs to be fixed before going live.    
   <br>**Solution**     
   By replacing the host name with the service host name the SSL certificate validation also works!

6. [x] The result set is too big for [certain requests](https://jes8u0qin8.execute-api.eu-central-1.amazonaws.com/Prod/accounts) and AWS Lambda throws an internal error: Response payload size exceeded maximum allowed payload size (6291556 bytes)    
   <br>**Solution**        
   Looks like there exists no solution and this is a hard limit of the AWS Lambda response. See [here](https://stackoverflow.com/a/46298295/2090109) and [here](https://docs.aws.amazon.com/lambda/latest/dg/gettingstarted-limits.html)    
   We are talking about a response size of 6 MBs, which is way too big for any sensible REST call!    
   *I will not fix this "error", instead I will return a 413 HTTP response if the response size is over a certain threshold value, telling the consumer that the response size is too big.*    
   Other solutions are listed in the following [blog post](https://theburningmonk.com/2020/04/hit-the-6mb-lambda-payload-limit-heres-what-you-can-do/)

### Needs to be done/defined by NOI

4. [ ] For a stable route domain naming register your own API Gateway with a custom domain to have more control over the domain/URL.

5. [ ] At the moment EVERY call to the Navision service works. This has to be tuned down and maybe even whitelisted.

7. [ ] CORS is not enabled     
   This can be easily fixed by configuring the API Gateway, but for better control over the applications that have access to the service we could/should specify the `Access-Control-Allow-Origin`