# Overview

We use [MongoDB Stitch](https://medium.com/@nparsons08/mongodb-stitch-your-application-backend-delivered-as-a-service-7cf21d979ed) in order to easily create endpoints that our front end can use to get all the documents necessary for displaying recent papers archived on https://arxiv.org/.

# Relevant Issues

Relevant Issues:
* https://github.com/paul-tqh-nguyen/arxiv_as_a_newspaper/issues/16

# Implementation Details

We currently only use one endpoint via [Stitch](https://medium.com/@nparsons08/mongodb-stitch-your-application-backend-delivered-as-a-service-7cf21d979ed) that simply retrieves all of our documents. We sort and display these documents on the front end side of things. 

The [Javascript](https://en.wikipedia.org/wiki/JavaScript) used in [Stitch](https://medium.com/@nparsons08/mongodb-stitch-your-application-backend-delivered-as-a-service-7cf21d979ed) for this endpoint is:
```
exports = function(payload, response) {
    const mongodb = context.services.get("mongodb-atlas");
    const db = mongodb.db("arxivRecentPapers");
    const collection = db.collection("recentPapers");
    const all_documents = collection.find({}).toArray();
    return  all_documents;
};
```

# Sanity Checking

To hit this endpoint, try the following (NOTE: This can flood your buffer as this grabs the whole DB):
```
curl https://webhooks.mongodb-stitch.com/api/client/v2.0/app/arxivnewspaperfetcher-mkmia/service/arXivNewsPaperListener/incoming_webhook/webhook0
```
To simply sanity check that the endpoint gets us something, try either of the following:
```
curl https://webhooks.mongodb-stitch.com/api/client/v2.0/app/arxivnewspaperfetcher-mkmia/service/arXivNewsPaperListener/incoming_webhook/webhook0 | wc
```
```
curl https://webhooks.mongodb-stitch.com/api/client/v2.0/app/arxivnewspaperfetcher-mkmia/service/arXivNewsPaperListener/incoming_webhook/webhook0 | cut -c1-5000
```

# Misc. Notes

If you're interested in using [Stitch](https://medium.com/@nparsons08/mongodb-stitch-your-application-backend-delivered-as-a-service-7cf21d979ed) for your own applications, I found this [tutorial](https://www.youtube.com/watch?v=WBEzGFpAnhY) particularly useful.