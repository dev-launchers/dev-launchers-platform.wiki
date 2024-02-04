This page contains a list of examples to demonstrate how to tackle a problem.

## Users Cannot Create New Account 
* Problem: Some new members reported that they cannot an account on our website to the backend team.
* Investigation:
  
1. First we tried to reproduce the issue. Our website uses Google single sign-on. We could log in to the website from an existing account, but we could not use a new gmail to create a new account. Although authentication seemed successful, we were redirected to the sign-in page.
2. We opened the network tab of the browser to see if any requests failed, but none of them returned 4xx or 5xx status code.
3. The problem might be with the backend. We checked the logs to see if there were any errors. However, the log shows no request returned 5xx status code.
4. We opened the admin dashboard of the backend to see if the new user was created. We found the new user which matches our finding in step 2 and 3.
5. At this point, the problem seems to be on the frontend side, so we opened the console of the browser. We noticed this error
```
failed to fetch TypeError: t.point is null
``` 
So the frontend was able to get the user data, but it failed to render it. 

- Resolution: The backend used to have a point collection, but it was removed during the strapi v3 to v4 migration as it's no longer used. Therefore, new users do not have points. The problem was fixed after we [remove point from the frontend](https://github.com/dev-launchers/dev-launchers-platform/commit/e4ad5acb159a27d7ac6a3d85b1eacc9f1894839c).

- Recommendation: Remember to also check console besides the network tab.
- Prevention: Next time the backend needs to remove a field, it should make sure the frontend is not still expecting it.
