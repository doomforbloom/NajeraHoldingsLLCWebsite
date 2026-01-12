<script>
    import { global } from "./Global.svelte";
</script>

<nav class="flex flex-row justify-between p-8">
    <h1 class="text-4xl text-primary">
        <a
            onclick={() => {
                global.display = "Home";
            }}
            href="#">Najera Holdings LLC</a
        >
    </h1>
    <ul class="flex flex-row justify-around w-1/8 text-lg">
        <li>
            <a
                href="#"
                onclick={() => {
                    global.display = "Email";
                }}
                class="text-primary">Shop</a
            >
        </li>
        <li>
            <a
                href="#"
                onclick={() => {
                    global.display = "Email";
                }}
                class="text-primary">About</a
            >
        </li>
    </ul>
</nav>
<div
    class="flex flex-col gap-5 justify-center items-center w-full h-fit p-10 py-20"
>
    <h3 class="text-5xl size-fit">About Us</h3>
    <p class="text-3xl size-fit">
        We are a small, independently owned business based in Austin, Texas,
        dedicated to providing high-quality technology, maker, and electronics
        products to our community and beyond. Our catalog includes a wide range
        of items, from 3D printer filaments and accessories to Raspberry Pis,
        networking equipment, and other tools for creators, engineers, students,
        and hobbyists. Whether you're building your first project or scaling up
        something bigger, we aim to offer reliable products that help bring
        ideas to life. We carefully select and inspect the items we offer so our
        customers can shop with confidence, knowing they are getting dependable,
        well-supported hardware and materials. We are constantly expanding and
        updating our product lineup, adding new tools, components, and
        technologies as they become available. To stay up to date with the
        latest additions, special offerings, and company news, feel free to
        email us and join our mailing list. We look forward to supporting your
        projects and being part of your creative journey.
    </p>
</div>
<div class="flex flex-row gap-5 justify-center items-center w-full h-100 p-20">
    <div class="flex flex-col gap-5 p-40 w-full">
        <h2 class="text-5xl">Want to learn more?</h2>
        <h3 class="text-3xl">
            Email us at <a href="mailto:najeraholdings@gmail.com"
                >najeraholdings@gmail.com</a
            > to learn more about us!
        </h3>
    </div>
    <div class="flex flex-col gap-4 w-full">
        <h2 class="text-4xl">Or leave a message below!</h2>
        <div class="flex flex-col">
            <label for="email">Email Address</label>
            <input
                class="p-3 w-md bg-white"
                type="email"
                name="email"
                id="email"
            />
        </div>
        <div class="flex flex-col">
            <label for="message">Message</label>
            <textarea
                class="bg-white w-md"
                id="message"
                name="message"
                rows="4"
                cols="50"
            ></textarea>
        </div>
        <button class="p-10 py-5 bg-gray-200 w-md" type="submit"
            >Send Message</button
        >
    </div>
</div>

<footer class="flex flex-row justify-between p-20">
    <div class="flex flex-col gap-2">
        <h4 class="text-3xl">Customer Assistance</h4>
        <hr />
        <a
            href="#"
            onclick={() => {
                global.display = "Email";
            }}>Shipping</a
        >
        <a
            href="#"
            onclick={() => {
                global.display = "Email";
            }}>Terms</a
        >
        <a
            href="#"
            onclick={() => {
                global.display = "Email";
            }}>Returns Policy</a
        >
        <a
            href="#"
            onclick={() => {
                global.display = "Email";
            }}>Privacy Policy</a
        >
        <br />
        <p>2026 Najera Holdings LLC</p>
    </div>
    <div class="flex flex-col gap-2">
        <h4 class="text-3xl">More Information</h4>
        <hr />
        <a
            href="#"
            onclick={() => {
                global.display = "Email";
            }}>Business, Education, and Government Sales</a
        >
        <a
            href="#"
            onclick={() => {
                global.display = "Email";
            }}>Jobs</a
        >
        <a
            href="#"
            onclick={() => {
                global.display = "Email";
            }}>Contact Us</a
        >
    </div>
</footer>
