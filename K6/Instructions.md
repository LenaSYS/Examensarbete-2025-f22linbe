> Instructions on how to get all data points (response times) from a API

Edit "test.js" and follow these steps:

1. Enter the number of users and iterations as desired
3. Change URL to the API you want to run the test on
4. Change the parameter value of book_text inside the payload to either 500 or 1000
5. Run the test `k6 run --out csv=<filename>.csv test.js`
6. Grep the duration values ` grep 'http_req_duration' <filename>.csv | cut -d',' -f3 > <new_filename>.csv`
