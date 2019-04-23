## Browse All API Endpoints

- `GET /`

- Usage: get all api endpoints

- Example cURL request:

  ```bash
  curl --request GET \
    --url https://feedback-analysis-grp-app.herokuapp.com/
  ```

- Example response body:

  ```json
  {
    "feedback": {
      "href": "https://feedback-analysis-grp-app.herokuapp.com/feedback"
    },
    "feedback_count": {
      "href": "https://feedback-analysis-grp-app.herokuapp.com/feedback/count"
    },
    "feedback_sentiment_count": {
      "href": "https://feedback-analysis-grp-app.herokuapp.com/feedback/sentiments/count"
    },
    "feedback_rating_average": {
      "href": "https://feedback-analysis-grp-app.herokuapp.com/feedback/rating/average"
    },
    "feedback_rating_count": {
      "href": "https://feedback-analysis-grp-app.herokuapp.com/feedback/rating/count"
    },
    "feedback_rating_negative": {
      "href": "https://feedback-analysis-grp-app.herokuapp.com/feedback/rating/negativeperday"
    },
    "feedback_common_phrases": {
      "href": "https://feedback-analysis-grp-app.herokuapp.com/feedback/commonphrases"
    },
    "dashboard": {
      "href": "https://feedback-analysis-grp-app.herokuapp.com/dashboard"
    }
  }
  ```

## Browse All Dashboards

- `GET /dashbaords`

- Usage: list all dashboards

- Example cURL request:

  ```bash
  curl --request GET \
    --url https://feedback-analysis-grp-app.herokuapp.com/dashbaords
  ```

- Example response body:

  ```json
  {
    "_embedded": {
      "dashboardList": [
        {
          "name": "Dashboard",
          "id": "e99f1a5e-5666-4f35-a08b-190aeeb2d0db",
          "_links": {
            "self": {
              "href": "https://feedback-analysis-grp-app.herokuapp.com/dashboards/e99f1a5e-5666-4f35-a08b-190aeeb2d0db"
            }
          }
        },
        {
          "name": "Test Me",
          "id": "f8007e1c-45f4-40e8-8ef8-4cb2ede711e4",
          "_links": {
            "self": {
              "href": "https://feedback-analysis-grp-app.herokuapp.com/dashboards/f8007e1c-45f4-40e8-8ef8-4cb2ede711e4"
            }
          }
        }
      ]
    },
    "_links": {
      "self": {
        "href": "https://feedback-analysis-grp-app.herokuapp.com/dashboards"
      }
    }
  }
  ```

## Retrieve One Dashboard

- `GET /dashboards/{id}`

- Usage: get a specific dashboard by ID

- URL parameter:

  - `id`: the ID of the dashboard

- Example cURL request:

  ```bash
  curl --request GET \
    --url https://feedback-analysis-grp-app.herokuapp.com/dashboards/e99f1a5e-5666-4f35-a08b-190aeeb2d0db
  ```

- Example response body:

  ```json
  {
    "name": "Dashboard",
    "id": "e99f1a5e-5666-4f35-a08b-190aeeb2d0db",
    "_links": {
      "self": {
        "href": "https://feedback-analysis-grp-app.herokuapp.com/dashboards/e99f1a5e-5666-4f35-a08b-190aeeb2d0db"
      }
    }
  }
  ```


## Create One Dashboard

- `POST /dashboards`

- Usage: create a new dashboard

- Request body:

  | Key  | Data Type | Default Value | Required |                     Description                      |
  | :--: | :-------: | :-----------: | :------: | :--------------------------------------------------: |
  | name |  string   |               |    *     | The name of the dashboard to create. Max length: 36. |

- Example cURL request:

  ```bash
  curl --request POST \
    --url https://feedback-analysis-grp-app.herokuapp.com/dashboards \
    --header 'Content-Type: application/json' \
    --data '{\n	"name": "My New App"\n}'
  ```

- Example response body:

  ```json
  {
    "name": "My New App",
    "id": "72accfc9-5a3b-49a9-9ddc-ccba9c0d0deb",
    "_links": {
      "self": {
        "href": "https://feedback-analysis-grp-app.herokuapp.com/dashboards/72accfc9-5a3b-49a9-9ddc-ccba9c0d0deb"
      }
    }
  }
  ```

- Possible error:
  - Code 400, the reference to store the dashboard could not be found
  - Code 412, the body of the request is not as expected 

## Update One Dashboard

- `PUT /dashboards/{id}`

- Usage: update a specific dashboard

- URL parameter:

  - `id`: the ID of the dashboard

- Request body:

  | Key  | Data Type | Default Value | Required |             Description              |
  | :--: | :-------: | :-----------: | :------: | :----------------------------------: |
  | name |  string   |               |    *     | The name of the dashboard to update. |

- Example cURL request:

  ```bash
  curl --request PUT \
    --url https://feedback-analysis-grp-app.herokuapp.com/dashboards/72accfc9-5a3b-49a9-9ddc-ccba9c0d0deb \
    --header 'Content-Type: application/json' \
    --data '{\n	"name": "My Old App"\n}'
  ```

- Example response body:

  ```json
  {
    "name": "My Old App",
    "id": "72accfc9-5a3b-49a9-9ddc-ccba9c0d0deb",
    "_links": {
      "self": {
        "href": "https://feedback-analysis-grp-app.herokuapp.com/dashboards/72accfc9-5a3b-49a9-9ddc-ccba9c0d0deb"
      }
    }
  }
  ```

- Possible error:
  - Code 400, the reference to store the new dashboard could not be found
  - Code 412, the body of the request is not as expected

## Delete One Dashboard

- `DELETE /dashboards/{id}`

- Usage: delete a specific dashboard

- URL parameter:

  - `id`: the ID of the dashboard

- Example cURL request:

  ```bash
  curl --request DELETE \
    --url https://feedback-analysis-grp-app.herokuapp.com/dashboards/72accfc9-5a3b-49a9-9ddc-ccba9c0d0deb
  ```

- Example response body:

  ```json
  
  ```

- Possible error:
  - Code 404, could not find the dashboard of the id

## Browse All Feedback

- `GET /dashbaords`

- Usage: list all feedback in a dashboard

- Query parameters:

  |     Key     | Default Value | Required |                         Description                          |
  | :---------: | :-----------: | :------: | :----------------------------------------------------------: |
  | dashboardId |               |    *     |  The ID of the dashboard containing the feedback to browse.  |
  |    query    |               |          |       To search for the feedback containing this text.       |
  |    since    |               |          | To search for the feedback created since this date. Format: timestamp. E.g. `1556013962597`. |
  |  sentiment  |               |          | To search for the feedback of this sentiment. All possible values: `POSITIVE`, `NEUTRAL`, `NEGATIVE`. |
  |   rating    |               |          | To search for the feedback of this rating. All possible values: `1`, `2`, `3`, `4`, `5`. |
  |   labelId   |               |          | To search for the feedback having these labels. Multiple label IDs are supported, e.g. `labelId={id1}&labelId={id2}&...` |
  |    page     |       1       |          |          Specify the page number of feedback list.           |
  |  pageSize   |      20       |          |           Sepcify the page size of feedback list.            |

- Example cURL request:

  ```bash
  curl --request GET \
    --url 'https://feedback-analysis-grp-app.herokuapp.com/feedback?dashboardId=f8007e1c-45f4-40e8-8ef8-4cb2ede711e4&query=great&since=1556014453501&sentiment=POSITIVE&rating=5&page=1&pageSize=20'
  ```

- Example response body:

  ```json
  {
    "_embedded": {
      "feedbackList": [
        {
          "dashboardId": "f8007e1c-45f4-40e8-8ef8-4cb2ede711e4",
          "created": "2019-04-23T10:17:34.000+0000",
          "rating": 5,
          "text": "Great",
          "sentiment": "POSITIVE",
          "pinned": false,
          "labels": [],
          "id": "c1f5243b-f9d1-4351-b775-d449e8904b00",
          "sentimentEnum": "POSITIVE",
          "_links": {
            "self": {
              "href": "https://feedback-analysis-grp-app.herokuapp.com/feedback/c1f5243b-f9d1-4351-b775-d449e8904b00"
            }
          }
        }
      ]
    },
    "_links": {
      "self": {
        "href": "https://feedback-analysis-grp-app.herokuapp.com/feedback?dashboardId=f8007e1c-45f4-40e8-8ef8-4cb2ede711e4&page=-1&pageSize=-1&query=great&since=1556014453501&sentiment=POSITIVE&rating=5{&labelId}",
        "templated": true
      },
      "count": {
        "href": "https://feedback-analysis-grp-app.herokuapp.com/feedback/count?dashboardId=f8007e1c-45f4-40e8-8ef8-4cb2ede711e4&query=great&since=1556014453501&sentiment=POSITIVE&rating=5{&labelId}",
        "templated": true
      },
      "sentiment_count": {
        "href": "https://feedback-analysis-grp-app.herokuapp.com/feedback/sentiments/count?dashboardId=f8007e1c-45f4-40e8-8ef8-4cb2ede711e4&query=great&since=1556014453501&sentiment=POSITIVE&rating=5{&labelId}",
        "templated": true
      },
      "rating_average": {
        "href": "https://feedback-analysis-grp-app.herokuapp.com/feedback/rating/average?dashboardId=f8007e1c-45f4-40e8-8ef8-4cb2ede711e4&query=great&since=1556014453501&sentiment=POSITIVE&rating=5{&labelId}",
        "templated": true
      },
      "rating_count": {
        "href": "https://feedback-analysis-grp-app.herokuapp.com/feedback/rating/count?dashboardId=f8007e1c-45f4-40e8-8ef8-4cb2ede711e4&query=great&since=1556014453501&sentiment=POSITIVE&rating=5{&labelId}",
        "templated": true
      },
      "rating_negative": {
        "href": "https://feedback-analysis-grp-app.herokuapp.com/feedback/rating/negativeperday?dashboardId=f8007e1c-45f4-40e8-8ef8-4cb2ede711e4&query=great&since=1556014453501&sentiment=POSITIVE&rating=5{&labelId}",
        "templated": true
      },
      "common_phrases": {
        "href": "https://feedback-analysis-grp-app.herokuapp.com/feedback/commonphrases?dashboardId=f8007e1c-45f4-40e8-8ef8-4cb2ede711e4&query=great&since=1556014453501&sentiment=POSITIVE&rating=5{&labelId}",
        "templated": true
      }
    }
  }
  ```

## Retrieve One Feedback

- `GET /feedback/{id}`

- Usage: get a specific feedback by ID

- URL parameter:

  - `id`: the ID of the feedback

- Example cURL request:

  ```bash
  curl --request GET \
    --url https://feedback-analysis-grp-app.herokuapp.com/feedback/c1f5243b-f9d1-4351-b775-d449e8904b00
  ```

- Example response body:

  ```json
  {
    "dashboardId": "f8007e1c-45f4-40e8-8ef8-4cb2ede711e4",
    "created": "2019-04-23T10:17:34.000+0000",
    "rating": 5,
    "text": "Great",
    "sentiment": "POSITIVE",
    "pinned": false,
    "labels": [],
    "id": "c1f5243b-f9d1-4351-b775-d449e8904b00",
    "sentimentEnum": "POSITIVE",
    "_links": {
      "self": {
        "href": "https://feedback-analysis-grp-app.herokuapp.com/feedback/c1f5243b-f9d1-4351-b775-d449e8904b00"
      }
    }
  }
  ```

- Possible error:
  - Code 404, could not find the feedback of the id

## Create One Feedback

- `POST /feedback`

- Usage: create a new feedback

- Request body:

  |     Key     | Data Type | Default Value | Required |                         Description                          |
  | :---------: | :-------: | :-----------: | :------: | :----------------------------------------------------------: |
  | dashboardId |  string   |               |          |      The ID of the dashboard to contain this feedback.       |
  |   rating    |  number   |               |          | The rating of feedback. All possible values: `1`, `2`, `3`, `4`, `5`. |
  |    text     |  string   |               |          |                    The text of feedback.                     |

- Example cURL request:

  ```bash
  curl --request POST \
  --url https://feedback-analysis-grp-app.herokuapp.com/feedback \
  --header 'Content-Type: application/json' \
  --data '{\n	"dashboardId": "f8007e1c-45f4-40e8-8ef8-4cb2ede711e4",\n	"rating": 4,\n	"text": "Nice app"\n}'
  ```

- Example response body:

  ```json
  {
    "dashboardId": "f8007e1c-45f4-40e8-8ef8-4cb2ede711e4",
    "created": "2019-04-23T10:53:21.761+0000",
    "rating": 4,
    "text": "Nice app",
    "sentiment": "POSITIVE",
    "pinned": false,
    "labels": null,
    "id": "9d1fadf6-e21b-4350-bf11-922c6a46f4bd",
    "sentimentEnum": "POSITIVE",
    "_links": {
      "self": {
        "href": "https://feedback-analysis-grp-app.herokuapp.com/feedback/9d1fadf6-e21b-4350-bf11-922c6a46f4bd"
      }
    }
  }
  ```

- Possible error:

  - Code 400, unable to parse the feedback
  - Code 404, unable to find dashboard
  - Code 412, the body of the request is not as expected (JSON format with a rating)
## Update One Feedback

- `PUT /feedback/{id}`

- Usage: update a specific feedback

- URL parameter:

  - `id`: the ID of the feedback

- Request body:

  |     Key     | Data Type | Default Value | Required |                         Description                          |
  | :---------: | :-------: | :-----------: | :------: | :----------------------------------------------------------: |
  | dashboardId |  string   |               |          | The ID of the dashboard to contain this feedback. (Not recommended.) |
  |   rating    |  number   |               |          | The rating of feedback. All possible values: `1`, `2`, `3`, `4`, `5`. |
  |    text     |  string   |               |          |                    The text of feedback.                     |
  |   pinned    |  boolean  |               |          |    Specify whether or not this feedback is pinned or not.    |
  |   labels    |   array   |               |          | Specify the labels of this feedback. Label structure: `{ "labelId": "id" }`. This will overwrite the original labels. |

- Example cURL request:

  ```bash
  curl --request PUT \
    --url https://feedback-analysis-grp-app.herokuapp.com/feedback/9d1fadf6-e21b-4350-bf11-922c6a46f4bd \
    --header 'Content-Type: application/json' \
    --data '{\n	"rating": 3,\n	"text": "Nice app!!!",\n	"pinned": true,\n	"labels": [{\n		"labelId": "d1d9b09c-72c5-4fc3-a3e1-7a6dead42b96"\n	}, {\n		"labelId": "b624d54f-ad1a-4fe1-9c32-95f61938e58a"\n	}]\n}'
  ```

- Example response body:

  ```json
  {
      "dashboardId": "f8007e1c-45f4-40e8-8ef8-4cb2ede711e4",
      "created": "2019-04-23T10:53:21.000+0000",
      "rating": 3,
      "text": "Nice app!!!",
      "sentiment": "POSITIVE",
      "pinned": true,
      "labels": [
          {
              "labelId": "d1d9b09c-72c5-4fc3-a3e1-7a6dead42b96",
              "dashboardId": "f8007e1c-45f4-40e8-8ef8-4cb2ede711e4",
              "name": "Low Priority",
              "color": "#27b0a2"
          },
          {
              "labelId": "b624d54f-ad1a-4fe1-9c32-95f61938e58a",
              "dashboardId": "f8007e1c-45f4-40e8-8ef8-4cb2ede711e4",
              "name": "Nice",
              "color": "#ff00b1"
          }
      ],
      "sentimentEnum": "POSITIVE",
      "id": "9d1fadf6-e21b-4350-bf11-922c6a46f4bd",
      "_links": {
          "self": {
              "href": "https://feedback-analysis-grp-app.herokuapp.com/feedback/9d1fadf6-e21b-4350-bf11-922c6a46f4bd"
          }
      }
  }
  ```

- Possible error:
  - Code 400, unable to parse the feedback
  - Code 404, unable to find dashboard or labels
  - Code 412, the body of the request is not as expected (JSON format with a rating)

## Delete One Feedback

- `DELETE /feedback/{id}`

- Usage: delete a specific feedback

- URL parameter:

  - `id`: the ID of the feedback

- Example cURL request:

  ```bash
  curl --request DELETE \
    --url https://feedback-analysis-grp-app.herokuapp.com/feedback/9d1fadf6-e21b-4350-bf11-922c6a46f4bd
  ```

- Example response body:

  ```json
  
  ```

- Possible error:
  - Code 404, could not find the feedback of the id

## Get Feedback Stats

- `GET /feedback/stats`

- Usage: get the status of feedback in a dashboard

- Query parameters:

  |     Key     | Default Value | Required |                         Description                          |
  | :---------: | :-----------: | :------: | :----------------------------------------------------------: |
  | dashboardId |               |    *     |  The ID of the dashboard containing the feedback to browse.  |
  |    query    |               |          |       To search for the feedback containing this text.       |
  |    since    |               |          | To search for the feedback created since this date. Format: timestamp. E.g. `1556013962597`. |
  |  sentiment  |               |          | To search for the feedback of this sentiment. All possible values: `POSITIVE`, `NEUTRAL`, `NEGATIVE`. |
  |   rating    |               |          | To search for the feedback of this rating. All possible values: `1`, `2`, `3`, `4`, `5`. |
  |   labelId   |               |          | To search for the feedback having these labels. Multiple label IDs are supported, e.g. `labelId={id1}&labelId={id2}&...` |
  |    page     |       1       |          |          Specify the page number of feedback list.           |
  |  pageSize   |      20       |          |           Sepcify the page size of feedback list.            |

- Example cURL request:

  ```bash
  curl --request GET \
    --url 'https://feedback-analysis-grp-app.herokuapp.com/feedback/stats?dashboardId=f8007e1c-45f4-40e8-8ef8-4cb2ede711e4&query=great&since=1556014453501&sentiment=POSITIVE&rating=5&page=1&pageSize=20'
  ```

- Example response body:

  ```json
  {
    "feedback": [
      {
        "dashboardId": "f8007e1c-45f4-40e8-8ef8-4cb2ede711e4",
        "created": 1556014654000,
        "rating": 5,
        "text": "Great",
        "sentiment": "POSITIVE",
        "pinned": false,
        "labels": [],
        "sentimentEnum": "POSITIVE",
        "id": "c1f5243b-f9d1-4351-b775-d449e8904b00",
        "links": [
          {
            "rel": "self",
            "href": "https://feedback-analysis-grp-app.herokuapp.com/feedback/c1f5243b-f9d1-4351-b775-d449e8904b00",
            "hreflang": null,
            "media": null,
            "title": null,
            "type": null,
            "deprecation": null
          }
        ]
      }
    ],
    "feedback_rating_average": 5,
    "dashboard_labels": [
      {
        "labelId": "b624d54f-ad1a-4fe1-9c32-95f61938e58a",
        "dashboardId": "f8007e1c-45f4-40e8-8ef8-4cb2ede711e4",
        "name": "Nice",
        "color": "#ff00b1",
        "links": [
          {
            "rel": "self",
            "href": "https://feedback-analysis-grp-app.herokuapp.com/labels/b624d54f-ad1a-4fe1-9c32-95f61938e58a",
            "hreflang": null,
            "media": null,
            "title": null,
            "type": null,
            "deprecation": null
          }
        ]
      },
      {
        "labelId": "d1d9b09c-72c5-4fc3-a3e1-7a6dead42b96",
        "dashboardId": "f8007e1c-45f4-40e8-8ef8-4cb2ede711e4",
        "name": "Low Priority",
        "color": "#27b0a2",
        "links": [
          {
            "rel": "self",
            "href": "https://feedback-analysis-grp-app.herokuapp.com/labels/d1d9b09c-72c5-4fc3-a3e1-7a6dead42b96",
            "hreflang": null,
            "media": null,
            "title": null,
            "type": null,
            "deprecation": null
          }
        ]
      }
    ],
    "dashboard_name": "WebApp Responses",
    "feedback_rating_negative": {
      "result": []
    },
    "feedback_common_phrases": {
      "result": []
    },
    "feedback_rating_count": {
      "1": 0,
      "2": 0,
      "3": 0,
      "4": 0,
      "5": 1
    },
    "feedback_sentiment_count": {
      "NEUTRAL": 0,
      "NEGATIVE": 0,
      "POSITIVE": 1
    },
    "feedback_count": 1
  }
  ```

- Possible errors:
  - Code 204, unable to serialize endpoints
  - Code 404, unable to find the dashboard

## Get Feedback Count

- `GET /feedback/count`

- Usage: get the count of feedback in a dashboard

- Query parameters:

  |     Key     | Default Value | Required |                         Description                          |
  | :---------: | :-----------: | :------: | :----------------------------------------------------------: |
  | dashboardId |               |    *     |  The ID of the dashboard containing the feedback to browse.  |
  |    query    |               |          |       To search for the feedback containing this text.       |
  |    since    |               |          | To search for the feedback created since this date. Format: timestamp. E.g. `1556013962597`. |
  |  sentiment  |               |          | To search for the feedback of this sentiment. All possible values: `POSITIVE`, `NEUTRAL`, `NEGATIVE`. |
  |   rating    |               |          | To search for the feedback of this rating. All possible values: `1`, `2`, `3`, `4`, `5`. |
  |   labelId   |               |          | To search for the feedback having these labels. Multiple label IDs are supported, e.g. `labelId={id1}&labelId={id2}&...` |

- Example cURL request:

  ```bash
  curl --request GET \
    --url 'https://feedback-analysis-grp-app.herokuapp.com/feedback/count?dashboardId=f8007e1c-45f4-40e8-8ef8-4cb2ede711e4&query=great&since=1556014453501&sentiment=POSITIVE&rating=5'
  ```

- Example response body:

  ```json
  {
    "count": 1
  }
  ```

- Possible errors:

  - Code 204, unable to serialize feedback count
  - Code 404, unable to find dashboard

## Get Feedback Sentiment Count

- `GET /feedback/sentiment/count`

- Usage: get the count of sentiments of feedback in a dashboard

- Query parameters:

  |     Key     | Default Value | Required |                         Description                          |
  | :---------: | :-----------: | :------: | :----------------------------------------------------------: |
  | dashboardId |               |    *     |  The ID of the dashboard containing the feedback to browse.  |
  |    query    |               |          |       To search for the feedback containing this text.       |
  |    since    |               |          | To search for the feedback created since this date. Format: timestamp. E.g. `1556013962597`. |
  |  sentiment  |               |          | To search for the feedback of this sentiment. All possible values: `POSITIVE`, `NEUTRAL`, `NEGATIVE`. |
  |   rating    |               |          | To search for the feedback of this rating. All possible values: `1`, `2`, `3`, `4`, `5`. |
  |   labelId   |               |          | To search for the feedback having these labels. Multiple label IDs are supported, e.g. `labelId={id1}&labelId={id2}&...` |

- Example cURL request:

  ```bash
  curl --request GET \
    --url 'https://feedback-analysis-grp-app.herokuapp.com/feedback/sentiment/count?dashboardId=f8007e1c-45f4-40e8-8ef8-4cb2ede711e4&query=great&since=1556014453501&sentiment=POSITIVE&rating=5'
  ```

- Example response body:

  ```json
  {
    "NEUTRAL": 0,
    "NEGATIVE": 0,
    "POSITIVE": 1
  }
  ```

- Possible errors:

  - Code 204, unable to serialize sentiment count
  - Code 404, unable to find dashboard

## Get Feedback Rating Count

- `GET /feedback/rating/count`

- Usage: get the count of sentiments of feedback in a dashboard

- Query parameters:

  |     Key     | Default Value | Required |                         Description                          |
  | :---------: | :-----------: | :------: | :----------------------------------------------------------: |
  | dashboardId |               |    *     |  The ID of the dashboard containing the feedback to browse.  |
  |    query    |               |          |       To search for the feedback containing this text.       |
  |    since    |               |          | To search for the feedback created since this date. Format: timestamp. E.g. `1556013962597`. |
  |  sentiment  |               |          | To search for the feedback of this sentiment. All possible values: `POSITIVE`, `NEUTRAL`, `NEGATIVE`. |
  |   rating    |               |          | To search for the feedback of this rating. All possible values: `1`, `2`, `3`, `4`, `5`. |
  |   labelId   |               |          | To search for the feedback having these labels. Multiple label IDs are supported, e.g. `labelId={id1}&labelId={id2}&...` |

- Example cURL request:

  ```bash
  curl --request GET \
    --url 'https://feedback-analysis-grp-app.herokuapp.com/feedback/rating/count?dashboardId=f8007e1c-45f4-40e8-8ef8-4cb2ede711e4&query=great&since=1556014453501&sentiment=POSITIVE&rating=5'
  ```

- Example response body:

  ```json
  {
    "1": 0,
    "2": 0,
    "3": 0,
    "4": 0,
    "5": 1
  }
  ```

- Possible errors:

  - Code 204, unable to serialize star rating counts
  - Code 404, unable to find dashboard

## Get Feedback Average Rating

- `GET /feedback/rating/average`

- Usage: get the average rating of feedback in a dashboard

- Query parameters:

  |     Key     | Default Value | Required |                         Description                          |
  | :---------: | :-----------: | :------: | :----------------------------------------------------------: |
  | dashboardId |               |    *     |  The ID of the dashboard containing the feedback to browse.  |
  |    query    |               |          |       To search for the feedback containing this text.       |
  |    since    |               |          | To search for the feedback created since this date. Format: timestamp. E.g. `1556013962597`. |
  |  sentiment  |               |          | To search for the feedback of this sentiment. All possible values: `POSITIVE`, `NEUTRAL`, `NEGATIVE`. |
  |   rating    |               |          | To search for the feedback of this rating. All possible values: `1`, `2`, `3`, `4`, `5`. |
  |   labelId   |               |          | To search for the feedback having these labels. Multiple label IDs are supported, e.g. `labelId={id1}&labelId={id2}&...` |

- Example cURL request:

  ```bash
  curl --request GET \
    --url 'https://feedback-analysis-grp-app.herokuapp.com/feedback/rating/average?dashboardId=f8007e1c-45f4-40e8-8ef8-4cb2ede711e4&query=great&since=1556014453501&sentiment=POSITIVE&rating=5'
  ```

- Example response body:

  ```json
  {
    "average": 5
  }
  ```

- Possible errors:

  - Code 204, unable to serialize average rating
  - Code 404, unable to find dashboard

## Get Negative Feedback Count Per Day

- `GET /feedback/rating/negativeperday`

- Usage: get the count of negative feedback per day in a dashboard

- Query parameters:

  |     Key     | Default Value | Required |                         Description                          |
  | :---------: | :-----------: | :------: | :----------------------------------------------------------: |
  | dashboardId |               |    *     |  The ID of the dashboard containing the feedback to browse.  |
  |    query    |               |          |       To search for the feedback containing this text.       |
  |    since    |               |          | To search for the feedback created since this date. Format: timestamp. E.g. `1556013962597`. |
  |  sentiment  |               |          | To search for the feedback of this sentiment. All possible values: `POSITIVE`, `NEUTRAL`, `NEGATIVE`. |
  |   rating    |               |          | To search for the feedback of this rating. All possible values: `1`, `2`, `3`, `4`, `5`. |
  |   labelId   |               |          | To search for the feedback having these labels. Multiple label IDs are supported, e.g. `labelId={id1}&labelId={id2}&...` |

- Example cURL request:

  ```bash
  curl --request GET \
    --url 'https://feedback-analysis-grp-app.herokuapp.com/feedback/rating/negativeperday?dashboardId=e99f1a5e-5666-4f35-a08b-190aeeb2d0db'
  ```

- Example response body:

  ```json
  {
    "result": [
      {
        "date": 1555891200000,
        "volume": 1
      },
      {
        "date": 1555632000000,
        "volume": 9
      }
    ]
  }
  ```

- Possible errors:

  - Code 204, unable to serialize average rating
  - Code 404, unable to find dashboard

## Get Feedback Common Phrases

- `GET /feedback/commonphrases`

- Usage: get common phrases of feedback in a dashboard

- Query parameters:

  |     Key     | Default Value | Required |                        Description                         |
  | :---------: | :-----------: | :------: | :--------------------------------------------------------: |
  | dashboardId |               |    *     | The ID of the dashboard containing the feedback to browse. |

- Example cURL request:

  ```bash
  curl --request GET \
    --url 'https://feedback-analysis-grp-app.herokuapp.com/feedback/commonphrases?dashboardId=e99f1a5e-5666-4f35-a08b-190aeeb2d0db'
  ```

- Example response body:

  ```json
  {
    "result": [
      {
        "term": "customer service",
        "frequency": 3,
        "score": 35.848383
      },
      {
        "term": "secure stopping",
        "frequency": 2,
        "score": 34.166684
      },
      {
        "term": "contact less",
        "frequency": 2,
        "score": 34.166684
      },
      {
        "term": "got touched",
        "frequency": 2,
        "score": 34.166684
      },
      {
        "term": "asks  passcode",
        "frequency": 2,
        "score": 25.625012
      },
      {
        "term": "passcode  log",
        "frequency": 2,
        "score": 25.625012
      },
      {
        "term": "friendly  nicely",
        "frequency": 2,
        "score": 25.625012
      },
      {
        "term": "soon  possible",
        "frequency": 2,
        "score": 25.625012
      },
      {
        "term": "use my money",
        "frequency": 2,
        "score": 25.625012
      },
      {
        "term": "management  save",
        "frequency": 2,
        "score": 25.625012
      }
    ]
  }
  ```

## Browse All Labels

- `GET /labels`

- Usage: list all labels in a dashboard

- Query parameters:

  |     Key     | Default Value | Required |                        Description                         |
  | :---------: | :-----------: | :------: | :--------------------------------------------------------: |
  | dashboardId |               |    *     | The ID of the dashboard containing the feedback to browse. |

- Example cURL request:

  ```bash
  curl --request GET \
    --url 'https://feedback-analysis-grp-app.herokuapp.com/labels?dashboardId=f8007e1c-45f4-40e8-8ef8-4cb2ede711e4'
  ```

- Example response body:

  ```json
  {
    "_embedded": {
      "labelList": [
        {
          "labelId": "b624d54f-ad1a-4fe1-9c32-95f61938e58a",
          "dashboardId": "f8007e1c-45f4-40e8-8ef8-4cb2ede711e4",
          "name": "Nice",
          "color": "#ff00b1",
          "_links": {
            "self": {
              "href": "https://feedback-analysis-grp-app.herokuapp.com/labels/b624d54f-ad1a-4fe1-9c32-95f61938e58a"
            }
          }
        },
        {
          "labelId": "d1d9b09c-72c5-4fc3-a3e1-7a6dead42b96",
          "dashboardId": "f8007e1c-45f4-40e8-8ef8-4cb2ede711e4",
          "name": "Low Priority",
          "color": "#27b0a2",
          "_links": {
            "self": {
              "href": "https://feedback-analysis-grp-app.herokuapp.com/labels/d1d9b09c-72c5-4fc3-a3e1-7a6dead42b96"
            }
          }
        }
      ]
    },
    "_links": {
      "self": {
        "href": "https://feedback-analysis-grp-app.herokuapp.com/labels"
      }
    }
  }
  ```

## Retrieve One Label

- `GET /labels/{id}`

- Usage: get a specific label

- URL parameter:

  - `id`: the ID of the dashboard

- Example cURL request:

  ```bash
  curl --request GET \
    --url https://feedback-analysis-grp-app.herokuapp.com/labels/24be9e2d-a256-4b60-9e3d-2626cf1f2f0d
  ```

- Example response body:

  ```json
  {
    "labelId": "24be9e2d-a256-4b60-9e3d-2626cf1f2f0d",
    "dashboardId": "e99f1a5e-5666-4f35-a08b-190aeeb2d0db",
    "name": "Low Priority",
    "color": "#2dc1cb",
    "_links": {
      "self": {
        "href": "https://feedback-analysis-grp-app.herokuapp.com/labels/24be9e2d-a256-4b60-9e3d-2626cf1f2f0d"
      }
    }
  }
  ```

## Create One Label

- `POST /labels`

- Usage: create a new label

- Request body:

  |     Key     | Data Type | Default Value | Required |                     Description                      |
  | :---------: | :-------: | :-----------: | :------: | :--------------------------------------------------: |
  | dashboardId |  string   |               |    *     |      The ID of dashboard containing this label.      |
  |    name     |  string   |               |    *     |   The name of the label to create. Max length: 36.   |
  |    color    |  string   |               |    *     | The hex color of the label to create. E.g. `#ff4400` |

- Example cURL request:

  ```bash
  curl --request POST \
    --url https://feedback-analysis-grp-app.herokuapp.com/labels \
    --header 'Content-Type: application/json' \
    --data '{\n	"dashboardId": "f8007e1c-45f4-40e8-8ef8-4cb2ede711e4",\n	"name": "Bug",\n	"color": "#ff4400"\n}'
  ```

- Example response body:

  ```json
  {
    "labelId": "99d6431b-aa46-4079-aaab-7c0ba0531497",
    "dashboardId": "f8007e1c-45f4-40e8-8ef8-4cb2ede711e4",
    "name": "Bug",
    "color": "#ff4400",
    "_links": {
      "self": {
        "href": "https://feedback-analysis-grp-app.herokuapp.com/labels/99d6431b-aa46-4079-aaab-7c0ba0531497"
      }
    }
  }
  ```

- Possible error:
  - Code 400, the reference to store the dashboard could not be found
  - Code 412, the body of the request is not as expected

## Update One Label

- `POST /labels/{id}`

- Usage: update an old label

- URL parameter:

  - `id`: the ID of the label

- Request body:

  |     Key     | Data Type | Default Value | Required |                         Description                          |
  | :---------: | :-------: | :-----------: | :------: | :----------------------------------------------------------: |
  | dashboardId |  string   |               |          | The ID of dashboard containing this label. [Not recommended.] |
  |    name     |  string   |               |          |       The name of the label to create. Max length: 36.       |
  |    color    |  string   |               |          |     The hex color of the label to create. E.g. `#ff4400`     |

- Example cURL request:

  ```bash
  curl --request PUT \
    --url https://feedback-analysis-grp-app.herokuapp.com/labels/99d6431b-aa46-4079-aaab-7c0ba0531497 \
    --header 'Content-Type: application/json' \
    --data '{\n	"name": "Buggy",\n	"color": "#ff4400"\n}'
  ```

- Example response body:

  ```json
  {
    "labelId": "99d6431b-aa46-4079-aaab-7c0ba0531497",
    "dashboardId": "f8007e1c-45f4-40e8-8ef8-4cb2ede711e4",
    "name": "Buggy",
    "color": "#ff4400",
    "_links": {
      "self": {
        "href": "https://feedback-analysis-grp-app.herokuapp.com/labels/99d6431b-aa46-4079-aaab-7c0ba0531497"
      }
    }
  }
  ```

- Possible error:

  - Code 400, the reference to store the dashboard could not be found
  - Code 412, the body of the request is not as expected

## Delete One Label

- `DELETE /labels/{id}`

- Usage: delete a specific label

- URL parameter:

  - `id`: the ID of the label

- Example cURL request:

  ```bash
  curl --request DELETE \
    --url https://feedback-analysis-grp-app.herokuapp.com/labels/99d6431b-aa46-4079-aaab-7c0ba0531497
  ```

- Example response body:

  ```json
  
  ```

- Possible error:
  - Code 404, could not find the label of the id