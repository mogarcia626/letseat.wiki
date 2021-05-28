Components will be organized as follows:
### Nav Bar (Global Header)  
  - LocationFilter  
  - Signup  
    - SignupForm (Modal)
  - Signin  
    - SigninForm (Modal)  
  - UpcomingReservationsButton  
    - UpcomingReservationsDropDown  
  - WelcomeMessage  
  - Signout  
  - SearchLink  
    - ReservationForm (Modal)  
      - ReservationConfirmation (Modal)  
      - ReservationError (Modal)

### `/`
- ReservationBanner  
  - ReservationForm  
    - ReservationConfirmation (Modal)  
    - ReservationError (Modal)
- RestaurantIndex  
  - RestaurantTonightIndex  
    - RestaurantTonight  
  - RestaurantCuisineIndex  
    - RestaurantCuisine  
  - RestaurantTagIndex  
    - RestaurantTag  
  - CuisineLinkIndex  
    - CuisineLinkIndex  
  - CityLinkIndex  
    -  CityLink  

### `/restaurant/:id`
- BannerImageIndex  
  - Image  
- Overview  
  - ReviewSummary  
- ImageIndex  
  - Image  
- MenuIndex  
  - MenuItem
- ReviewIndex  
  - MainReviewSummary  
  - ReviewSearchBar  
  - ReviewItem  
- VerticalReservationForm  
  - ReservationConfirmation (Modal)  
  - ReservationError (Modal)
- RestaurantInfo  
### `/user/:id`  
- UserReservationIndex  
  -UserUpcomingReservationIndex  
    - UserUpcomingReservationItem  
      - EditReservationForm (Modal)
  -UserPastReservationIndex  
    - UserPastReservationItem  
      - ReviewForm (Modal)
### `/user/:id/restaurants`
- RestaurantIndex  
  - RestaurantItem  
    - EditRestaurantForm  
    - RestaurantReservationItem  
### `/user/:id/restaurant/new`  
- BannerImageIndex  
  - Image 
- RestaurantForm




