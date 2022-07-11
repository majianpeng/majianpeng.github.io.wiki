# # how to use warp
##  warp put --host=localhost:8000  --obj.size 64KB --encrypt --access-key="0555b35654ad1656d804" --secret-key="h7GhxuBLTrlhVUyxSPUKUV8r/2EI4ngqJxD7iBdBYLhwluN30JaT3Q=="
##   how to know the "access-key" & "secret-key"
 ### all in one deploy w/ RGW
   * setting up user testid
   * setting up s3-test users
   * setting up user tester

   * S3 User Info:
    access key:  0555b35654ad1656d804
    secret key:  h7GhxuBLTrlhVUyxSPUKUV8r/2EI4ngqJxD7iBdBYLhwluN30JaT3Q==

   * Swift User Info:
      account   : test
      user      : tester
      password  : testing

   start rgw on http://localhost:8000


# How to enable compression on RGW?
https://toutiao.io/posts/m1qel1/preview