<script>
    import { global } from "./Global.svelte";
</script>
<nav class="flex flex-row justify-between p-8">
  <h1 class="text-4xl text-primary"><a onclick={() => {global.display = "Home"}} href="#">Najera Holdings LLC</a></h1>
  <ul class="flex flex-row justify-around w-1/8 text-lg">
    <li><a href="#" onclick={() => {global.display = "Email"}} class="text-primary">Shop</a></li>
    <li><a href="#" onclick={() => {global.display = "Email"}} class="text-primary">About</a></li>
  </ul>
</nav>
<div class="grid">
  <img
    class="col-1 row-1"
    src="src/assets/schematics.jpg"
    alt="Chalkboard with schematics"
  />
  <div
    class="flex flex-col justify-evenly col-1 row-1 self-center items-center gap-4 justify-self-center text-7xl"
  >
    <div class=" bg-secondary p-8">Shop with us!</div>
    <img
      class="w-15 text-black bg-secondary p-2"
      src="src/assets/arrowdown.svg"
      alt="arrow down"
    />
  </div>
</div>
<div class="flex flex-row items-center justify-evenly">
  <img
    class="size-1/4 p-15"
    src="src/assets/prusalogoblack.jpg"
    alt="prusa research"
  />
  <p class="text-5xl text-primary">Now offering Prusa Research Products!</p>
</div>

<hr />

<section class="p-15 bg-gray-300">
  <div class="flex flex-row justify-between">
    <h3 class="text-5xl">Featured Prusa Collection</h3>
    <button onclick={() => {global.display = "Email"}} class="text-xl font-bold p-2 border-4">Shop Now</button>
  </div>

  <ul
    class="flex flex-row shrink-0 gap-5 p-10 w-full overflow-x-auto flex-nowrap"
  >
    <li
      class="flex flex-col items-start gap-2 h-fit p-10 bg-secondary shrink-0 min-w-20 max-w-160"
    >
      <img class="p-2" src="src/assets/prusament24.jpg" alt="prusament" />
      <p class="text-2xl">Prusament</p>
      <p class="text-xl">Email us to see price!</p>
    </li>
    <li
      class="flex flex-col items-start gap-2 h-fit p-10 bg-secondary shrink-0 min-w-20 max-w-140"
    >
      <img class="p-2" src="src/assets/sl101.jpg" alt="sl101" />
      <p class="text-2xl">SL1</p>
      <p class="text-xl">Email us to see price!</p>
    </li>
    <li
      class="flex flex-col items-start gap-2 h-fit p-10 bg-secondary shrink-0 min-w-20 max-w-105"
    >
      <img
        class="p-2"
        src="src/assets/satinpowder.webp"
        alt="satin powder prusa plate"
      />
      <p class="text-2xl">Prusa Powdered Bed</p>
      <p class="text-xl">Email us to see price!</p>
    </li>
    <li
      class="flex flex-col items-start gap-2 h-fit p-10 bg-secondary shrink-0 min-w-20 max-w-113"
    >
      <img class="p-2" src="src/assets/cw1s.webp" alt="cw1s" />
      <p class="text-2xl">CW1S</p>
      <p class="text-xl">Email us to see price!</p>
    </li>
    <li
      class="flex flex-col items-start gap-2 h-fit p-10 bg-secondary shrink-0 min-w-20 max-w-165"
    >
      <img
        class="p-2"
        src="src/assets/conversionkit.webp"
        alt="conversion kit"
      />
      <p class="text-2xl">MK4S to Core ONE</p>
      <p class="text-xl">Email us to see price!</p>
    </li>
  </ul>
</section>

<hr />

<section class="p-15 bg-gray-300">
  <div class="flex flex-row justify-between">
    <h3 class="text-5xl">Other Items We Offer!</h3>
    <button onclick={() => {global.display = "Email"}} class="text-xl font-bold p-2 border-4">Shop Now</button>
  </div>

  <ul
    class="flex flex-row shrink-0 gap-5 p-10 w-full overflow-x-auto flex-nowrap"
  >
    <li
      class="flex flex-col items-start gap-2 h-fit p-10 bg-secondary shrink-0 min-w-20 max-w-130"
    >
      <img class="p-2" src="src/assets/arduinouno.jpg" alt="arduino uno" />
      <p class="text-2xl">Arduino UNO</p>
      <p class="text-xl">Email us to see price!</p>
    </li>
    <li
      class="flex flex-col items-start gap-2 h-fit p-10 bg-secondary shrink-0 min-w-20 max-w-110"
    >
      <img class="p-2" src="src/assets/router.jpg" alt="router" />
      <p class="text-2xl">GLi.Net Routers</p>
      <p class="text-xl">Email us to see price!</p>
    </li>
    <li
      class="flex flex-col items-start gap-2 h-fit p-10 bg-secondary shrink-0 min-w-20 max-w-105"
    >
      <img
        class="p-2"
        src="src/assets/soldering.jpg"
        alt="satin powder prusa plate"
      />
      <p class="text-2xl">Soldering Equipment</p>
      <p class="text-xl">Email us to see price!</p>
    </li>
    <li
      class="flex flex-col items-start gap-2 h-fit p-10 bg-secondary shrink-0 min-w-20 max-w-155"
    >
      <img class="p-2" src="src/assets/sunlublackfilament.jpg" alt="cw1s" />
      <p class="text-2xl">Sunlu Filaments</p>
      <p class="text-xl">Email us to see price!</p>
    </li>
  </ul>
</section>

<section>
  <div class="flex flex-row items-center gap-8 p-20 bg-gray-200">
    <img
      class="min-w-20 max-w-170"
      src="src/assets/support.jpg"
      alt="support"
    />
    <div class="w-fit flex flex-col items-center">
      <div class="flex flex-col gap-2 w-full h-full p-8 bg-gray-300">
        <h2 class="text-3xl">Got any questions?</h2>
        <p class="text-xl">Email us!</p>
        <hr />
        <p>
          We are here to provide the best user experience when purchasing our
          items
        </p>
      </div>
      <ul class="flex flex-row gap-5 p-8 bg-gray-400">
        <li class="flex flex-col">
          <h2 class="text-2xl">Superior Selection</h2>
          <p class="text-xl">
            All products have been carefully inspected to ensure high quality
          </p>
        </li>
        <li class="flex flex-col">
          <h2 class="text-2xl">American Business</h2>
          <p class="text-xl">
            We take pride in being an American entity. Support local!
          </p>
        </li>
      </ul>
    </div>
  </div>
</section>
<footer class="flex flex-row justify-between p-20">
  <div class="flex flex-col gap-2">
    <h4 class="text-3xl">Customer Assistance</h4>
    <hr>
    <a href="#" onclick={() => {global.display = "Email"}}>Shipping</a>
    <a href="#" onclick={() => {global.display = "Email"}}>Terms</a>
    <a href="#" onclick={() => {global.display = "Email"}}>Returns Policy</a>
    <a href="#" onclick={() => {global.display = "Email"}}>Privacy Policy</a>
    <br>
    <p>2026 Najera Holdings LLC</p>
  </div>
  <div class="flex flex-col gap-2">
    <h4 class="text-3xl">More Information</h4>
    <hr>
    <a href="#" onclick={() => {global.display = "Email"}}>Business, Education, and Government Sales</a>
    <a href="#" onclick={() => {global.display = "Email"}}>Jobs</a>
    <a href="#" onclick={() => {global.display = "Email"}}>Contact Us</a>
  </div>
</footer>