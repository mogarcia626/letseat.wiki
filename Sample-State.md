```js
{
    entities: {
        users: {
            1: {
                id:  1,
                firstName: 'Anthony',
                lastName: 'Bourdain',
                email: 'abourdain@yahoo.com',
                phoneNo: '(904)253-8123'    
            },
            2: {
                id:  2,
                firstName: 'Eddie',
                lastName: 'Huang',
                email: 'ehuang@gmail.com',
                phoneNo: '(368)732-9039'    
            },
            3: {
                id:  3,
                firstName: 'Guy',
                lastName: 'Fieri',
                email: 'gfieri@gmail.com',
                phoneNo: '(368)732-9039'    
            },
        },
        restaurants: {
            1: {
                id: 1,
                name: 'Shawarmaji',
                email: 'shawarmaji@yahoo.com',
                phoneNo: '(510)397-9817',
                streetAddress: '2123 Franklin St',
                city: 'Oakland'
                capacity: 20,
                cuisine: 'Arabic',
                tags: ['Halal', 'Vegan Friendly', 'Locally Owned & Operated'],
                menu: ['Chicken Shawarma', 'Lamb Shawarma', 'Al Pastor Shawarma', 'Falafel'],
                owner_id: 25,
                description: 'Shawarma and falafel from the streets of Amman Jordan to Oakland!',
                schedule: {
                    mon: [11, 22],
                    tue: [11, 22],
                    wed: [11, 22],
                    thu: [11, 22],
                    fri: [11, 22],
                    sat: [11, 22],
                    sun: [11, 22]
                }
            },
            2: {
                id: 2,
                name: 'Aburaya Japanese Fried Chicken',
                email: 'shawarmaji@yahoo.com',
                phoneNo: '(510)502-7743',
                streetAddress: '362 17th St',
                city: 'Oakland'
                capacity: 12,
                cuisine: 'Fried Chicken',
                tags: ['Vegan Friendly', 'Locally Owned & Operated'],
                menu: ['Umami Salt', 'Garlic Miso', 'Japanese Curry'],
                owner_id: 442,
                description: 'Punk rock influenced restaurant specializing in Japanese fried chicken  
                             and seasonal izakaya plates. Everything is freshly made in house, from  
                             marinades to sauces and seasonings.',
                schedule: {
                    mon: [11, 21],
                    tue: [11, 21],
                    wed: [11, 21],
                    thu: [11, 21],
                    fri: [11, 21],
                    sat: [17, 21],
                    sun: []
                },                   
            },
            3: {
                id: 3,
                name: 'Champa Garden',
                email: 'champa@gmail.com',
                phoneNo: '(510)238-8819',
                streetAddress: '2102 8th Ave',
                city: 'Oakland'
                capacity: 30,
                cuisine: 'Thai',
                tags: ['Vegan Friendly', 'Casual Dining', '$30 and under'],
                menu: ['Pad Thai Noodles', 'Lao Sausages', 'Papaya Salad'],
                owner_id: 581,
                description: 'Champa Garden is a casual Laotian restaurant. The inside is comfortable  
                             and welcoming, with red string lights hanging above the front desk  
                             counter and a disco ball spinning in the back. There is plenty of art on  
                             the walls as well, giving guests something to look at while they wait for  
                             their meal to arrive. There are plenty of large and small tables alike to  
                             accommodate all sizes of parties.',
                schedule: {
                    mon: [11, 15, 17, 20.5],
                    tue: [11, 15, 17, 20.5],
                    wed: [11, 15, 17, 20.5],
                    thu: [11, 15, 17, 20.5],
                    fri: [11, 15, 17, 20.5],
                    sat: [11, 15, 17, 20.5],
                    sun: [11, 15, 17, 20.5]
                },                   
            }
        },
        reservations: {
            1: {
                id: 1,
                time: <DateTime: 2021-05-28T19:45:00+00:00 ((2459363j,71100s,0n),+0s,2299161j)>,
                partySize: 4,
                userId: 2,
                restaurantId: 3
            },
            2: {
                id: 2,
                time: <DateTime: 2021-06-02T19:45:00+00:00 ((2459368j,71100s,0n),+0s,2299161j)>,
                partySize: 2,
                userId: 3,
                restaurantId: 1
            },
            3: {
                id: 3,
                time: <DateTime: 2021-06-01T21:30:00+00:00 ((2459367j,77400s,0n),+0s,2299161j)>,
                partySize: 3,
                userId: 1,
                restaurantId: 2
            }
        },
        reviews: {
            1: {
                id: 1,
                comment: 'The food was ok, but I\'m giving this place 3 stars because the waiter was  
                          so rude, and wouldn\'t give me free food.',
                filterTags: [],
                starRatings: [3, 1, 3, 3],
                userId: 26,
                restaurantId: 3
                reservationId: 1,
            },
            2: {
                id: 2,
                comment: 'This place makes the best shawarma I\'ve ever had! The @Al Pastor Shawarma  
                          was unreal! wow!',
                filterTags: ['Al Pastor Shawarma'],
                starRatings: [5, 5, 5, 5],
                userId: 80,
                restaurantId: 1
                reservationId: 3,
            },
            3: {
                id: 3,
                comment: 'Long wait and the line moved really slow. Great fried chicken though',
                filterTags: ['Al Pastor Shawarma'],
                starRatings: [5, 2, 5, 5],
                userId: 61,
                restaurantId: 2
                reservationId: 2,
            }
        }
        ui: {
            loading: true/false,
            modal: 'sign up'/'none'
        },
        errors: {
            login: ['Incorrect username/password combination'],
            reservationForm: [''],
            reviewForm: ["Review body cannot be empty", "Title cannot be empty"]
        },
        session: { currentUserId: 420 }
    }
}
```
