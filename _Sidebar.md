`<!doctype html>
<html lang="en">
  <head>
    <!-- Required meta tags -->
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
  <!-- fontawesome -->
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/5.9.0/css/all.min.css" integrity="sha512-q3eWabyZPc1XTCmF+8/LuE1ozpg5xxn7iO89yfSOd5/oKvyqLngoNGsx8jq92Y8eXJ/IRxQbEC+FGSYxtk2oiw==" crossorigin="anonymous" referrerpolicy="no-referrer" />
<style>
@import url("https://fonts.googleapis.com/css?family=Lato:400,700");

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
  font-family: Lato, sans-serif;
}

.container {
  min-height: 100vh;
  background: url("https://images.unsplash.com/photo-1598112152963-535bfc3596f4?crop=entropy&cs=srgb&fm=jpg&ixid=M3wzMjM4NDZ8MHwxfHJhbmRvbXx8fHx8fHx8fDE3MjExMjkyMjN8&ixlib=rb-4.0.3&q=85")
    no-repeat center;
  background-size: cover;
  position: relative;
}

#open-sidebar {
  display: none;
}

#open-sidebar:checked ~ .bars {
  transition: 0.5s ease-in;
  display: none;
}
#open-sidebar:checked ~ .sidebar {
  transform: translatex(0px);
}

.bars {
  position: absolute;
  left: 30px;
  top: 15px;
  color: red;
  font-size: 30px;
  transition: 0.5s ease-in;
}

.bars:hover {
  transform: scale(1.2);
  cursor: pointer;
  transition: 0.3s ease-in;
}

.sidebar {
  min-height: 100vh;
  width: 300px;
  box-shadow: 0 0 5px 3px rgba(0, 0, 200, 0.2);
  background-color: rgba(170, 0, 50, 0.1);
  /*   border: 1px solid red; */
  position: relative;
  transform: translatex(-303px);
  transition: 0.4s ease-in;
}

.logo {
  padding: 20px;
  box-shadow: 0 0 5px 3px rgba(0, 0, 200, 0.2);
}

.logo a {
  text-decoration: none;
  color: red;
  font-size: 22px;
  font-weight: 700;
  margin-left: 30px;
}

.times {
  position: absolute;
  right: 30px;
  top: 20px;
  font-size: 25px;
  color: red;
  transition: 0.3s ease-in;
}

.times:hover {
  transform: scale(1.2);
  cursor: pointer;
}

.nav-list {
  list-style-type: none;
}

.nav-list:first-child {
  margin-top: 20px;
}

.nav-list a {
  display: inline-block;
  padding: 15px;
  color: red;
  text-decoration: none;
  font-size: 17px;
  transition: 0.3s ease-in;
}

.nav-list a:hover {
  transform: translatex(10px) scale(1.1);
}

.nav-link-icon {
  padding-right: 7px;
  font-size: 18px;
}

.social-media {
  width: 100%;
  text-align: center;
  position: absolute;
  bottom: 50px;
}

.social-media a {
  text-decoration: none;
  color: red;
}

.social-media a:hover .social-icon {
  transform: scale(1.2);
}

.social-icon {
  font-size: 22px;
  padding: 5px 10px;
  transition: 0.3s ease-in;
}

</style>
  </head>
  <body>

<div class="container">
  <input type="checkbox" id="open-sidebar">
  <label for="open-sidebar" class="bars">
    <i class="fas fa-bars"></i>
  </label>
  <div class="sidebar">
    <div class="logo">
      <a href="#">Sidebar Menu</a>
      <label for="open-sidebar" class="times">
        <i class="fas fa-times"></i>
      </label>
    </div>
    <div class="nav">
      <ul>
        <li class="nav-list">
          <a href="#">
            <i class="fas fa-home nav-link-icon"></i>
            Home
          </a>
        </li>
        <li class="nav-list">
          <a href="#">
            <i class="fas fa-sliders-h nav-link-icon"></i>
            Services
          </a>
        </li>
        <li class="nav-list">
          <a href="#">
            <i class="fas fa-comments nav-link-icon"></i>
            Feedbacks
          </a>
        </li>
        <li class="nav-list">
          <a href="#">
            <i class="fas fa-question-circle nav-link-icon"></i>
            About Us
          </a>
        </li>
        <li class="nav-list">
          <a href="#">
            <i class="fas fa-phone-volume nav-link-icon"></i>
            Contact Us
          </a>
        </li>
      </ul>
    </div>
    <div class="social-media">
      <a href="#">
        <i class="fab fa-facebook-f social-icon"></i>
      </a>
      <a href="#">
        <i class="fab fa-twitter social-icon"></i>
      </a>
      <a href="#">
        <i class="fab fa-instagram social-icon"></i>
      </a>
      <a href="#">
        <i class="fab fa-youtube social-icon"></i>
      </a>
    </div>
  </div>
</div>
  </body>
</html>`