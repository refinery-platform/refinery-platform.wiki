[REST API coding style guidelines](https://github.com/parklab/refinery-platform/wiki/coding-style-guide#rest-api)

API v2 (implemented using Django REST Framework):
* new API URL namespace: `/api/v2/*`

## Django REST Framework Examples:

- [mozilla/idea-town](https://github.com/mozilla/idea-town)
    * `urls.py` - [Example With Explicitly Defined Api Endpoints](https://github.com/mozilla/idea-town/blob/0342234b7a732ceec0398ba55fb0beda4dc4d45e/idea_town/experiments/urls.py)
    * `views.py` - [Example using `ApiView` and Explicitly Defining HTTP Methods](https://github.com/mozilla/idea-town/blob/b5ebd03f1da4d667be80691195ff147b0c124772/idea_town/metrics/views.py#L15)
    * `serializers.py` - [Example With `HyperlinkedModelSerializer`](https://github.com/mozilla/idea-town/blob/ed265be5a5b7c6c3c9d0e60157b339e5ffb19cfa/idea_town/experiments/serializers.py)
- [mozilla/zamboni](https://github.com/mozilla/zamboni)
    * `urls.py` - [Example with `<Viewset>.as_view()` & `include(router.urls)`](https://github.com/mozilla/zamboni/blob/302d024317120ff1dac96b5019100ea78e7573fb/mkt/api/v2/urls.py)
    * `views.py` - [Example with Viewsets Specifying Allowed HTTP Methods](https://github.com/mozilla/zamboni/blob/eba1c06f0e965b50adc402e09f5ef6cda3000a3a/mkt/account/views.py#L81)
    * `serializers.py` - [Example With `ModelSerializer`](https://github.com/mozilla/zamboni/blob/c21f611eb90f795eefee4c3e76e2c2c9bd8889e6/mkt/reviewers/serializers.py#L9)