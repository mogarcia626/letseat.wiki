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

### `/restaurant/:name`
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
