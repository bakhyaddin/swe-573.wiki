# Twitter API

In order to get results from twitter, we need to have a twitter developer account.   
After the registration, we are given following information:

consumer_key   
consumer_secret   
access_token   
token_secret   
bearer_token   

There is recommended python library which is called ```twipy```.  In this project, code examples from there the following link is used to make request and results.   

https://github.com/twitterdev/Twitter-API-v2-sample-code

Basically only access_token is used in this project to fetch twits.   


Example Request in Json:    
```
{
    "data": [
        {
            "created_at": "2021-02-02T16:01:28.000Z",
            "id": "1356633846880620547",
            "text": "Detailed solutions for pandemic hit countries #GDP contract.\nA. https://t.co/lRggnnqPRH\nB. https://t.co/YWtBII4D80\nC. https://t.co/b7vDIYSvnk\n\n@biopinio @bencasselman @JWMason1 @M_C_Klein @bencowling88 @Benny_Dayal @ONfinance @JPubEcon @PJTheEconomist @JobsEconomist @JohnCornyn"
        },
        {
            "created_at": "2021-02-02T16:01:23.000Z",
            "id": "1356633824793251840",
            "text": "RT @mvritxv: Hi all, on 01.28.2021 I lost my beloved father to Covid19, 27 days after his birthday (Jan 1st). We lost a loving son, husband…"
        },
        {
            "created_at": "2021-02-02T16:00:57.000Z",
            "id": "1356633714806181891",
            "text": "The Fastest Growing Sectors of Startup Fundraising in 2020 by @ttunguz https://t.co/NsqSBRehrw #startups #venturecapital #fundraising https://t.co/k27reDBv5P"
        },
        {
            "created_at": "2021-02-02T16:00:40.000Z",
            "id": "1356633644656451587",
            "text": "RT @mvritxv: Hi all, on 01.28.2021 I lost my beloved father to Covid19, 27 days after his birthday (Jan 1st). We lost a loving son, husband…"
        },
        {
            "created_at": "2021-02-02T16:00:35.000Z",
            "id": "1356633625232617474",
            "text": "RT @Leslie_M: @DFisman @fordnation The handling of Covid19 by our Premier and his MPP’s has been disgraceful. Sitting on Federal funds mean…"
        },
}

```



