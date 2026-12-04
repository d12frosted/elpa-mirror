OAuth2 request package interface.

Sample usage:

  (setq token
        (let ((auth-url "https://login.example.com/authorize")
              (token-url "https://login.example.com/token")
              (client-id "YOUR_CLIENT_ID")
              (client-secret (getenv "OAUTH_CLIENT_SECRET"))
              (scope "read"))
          (oauth2-auth-and-store
           auth-url token-url scope client-id client-secret
           "https://app.example.com/callback" nil nil "api.example.com" t)))

  (oauth2-request token "https://api.example.com/endpoint"
    :success (lambda (&rest result)
               (message "%s" (plist-get result :data))))
