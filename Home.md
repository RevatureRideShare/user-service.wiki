# What does the User Service consist of?

## User Table (In PostgreSQL database for table users)
* user_id primary key numeric 	 	
* email not null unique varchar(50) 
* first_name not null varchar(50) 	 	
* last_name not null varchar(50)
* phone_number not null varchar(20)
* role not null (rider, driver) varchar (25)
* ride_status not null (active, inactive) varchar (25) 	
* account_status boolean 
* location_id (location table) numeric

## Car Table (In PostgreSQL database for table car)
* car_id pk numeric 	
* user_id (from user table) not null numeric
* seats not null numeric

## User Bean
* int userID;
* String email;
* String firstName;
* String lastName;
* String phoneNumber;
* enum rideStatus;
* enum role;
* boolean accountStatus;
* int housingLocationID;

## UserDto Bean
* String email;
* String firstName;
* String lastName;
* String phoneNumber;
* String rideStatus;
* String role;
* boolean accountStatus;
* HouseLocation houseLocation;
* CarDto carDto;

## Car Bean
* int carID;
* int userID;
* int seatNumber;

## CarDto Bean
* int seatNumber;

## HouseLocation Bean
* int locationID;
* String address1;
* String address2;
* String city;
* String state;
* String zipCode;
* String housingLocationName;
* TrainingLocation trainingLocation;

## TrainingLocation Bean
* int trainingLocationID;
* String trainingLocationName;

## User Repo (Additional methods)
** User findByEmail(String email);
** List<User> findAllByRole(Role role);

## Car Repo (Additional methods)
** Car findByUserID(int userID);

## User Service
* List<User> getAllUsers();
* User createUser(User user);
* User updateUser(User user);
* User patchUser(User user);
* List<User> getAllUsersByRole(Role role);
* User getUserByEmail(String email);

## UserDto Service
* User translateDtoInput(UserDto userDto); - Translates UserDto to User
* UserDto translateDtoOutput(User user, Car car); - Translates User with their car to UserDto
* UserDto translateDtoOutput(User user, HouseLocation houseLocation); - Translates User with their HouseLocation to UserDto
* UserDto translateDtoOutput(User user, Car car, HouseLocation houseLocation); - Translates User with their HouseLocation and Car to UserDto
* List<UserDto> translateDtoOutput(List<User> listUser); - Translates list of User to list of UserDto

## Car Service
* Car getCarByEmail(String email);
* Car createCar(Car car);
* Optional<Car> getCarByID(int carID);
* List<Car> getAllCars();

## User Controller
* POST ("/user") - ResponseEntity<?> createUser(@RequestBody UserDto userDto);
* PUT ("/user/{email}) - ResponseEntity<?> updateUser(@PathVariable String email, @RequestBody UserDto userDto);
* PATCH ("/user/{email}) - ResponseEntity<?> activateOrInactivateUser(@PathVariable String email, @RequestBody UserDto userDto);
* GET ("/user/") - ResponseEntity<?> getAllUsersByRole(@QueryParam("role") Role role);
* GET ("/user") - ResponseEntity<?> getAllUsers();
* GET ("/user/{email}") - ResponseEntity<?> getUser(@PathVariable String email);

## Car Controller
* POST ("/car") - Car createCar(Car car);
* GET ("/car/{email}/car") - Car getCar(@PathVariable String email);