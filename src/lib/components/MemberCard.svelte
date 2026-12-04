<script>
    import Linkedin from "$lib/assets/linkedin.png";
    import Bluesky from "$lib/assets/bsky.png";
    import Github from "$lib/assets/github.png";

    let {
        name = "Firstname Lastname",
        title = "Title",
        birthday = "Jan 1",
        desc = "Lorem ipsum dolor",
        pic = "",
        linkedin = "",
        bsky ="",
        github = ""
    } = $props();
</script>

<div class="flex p-5 px-3 bg-ac-light-moss-green w-1/2 rounded-3xl shadow-md">
    <div class="px-12 pb-5 pt-3 my-5 w-full flex bg-ac-moss-green items-center">
        <img src={pic} alt="img" class="w-35 h-35 rounded-lg border-5 border-ac-light-moss-green"/>

        <div class="relative flex flex-col">
            <p class="pl-5 font-bold text-lg"> {name} </p>
            <p class="pl-5 italic"> {title} </p>
            <p class="pl-5"> Born {birthday} </p>
            <p class="pl-5 pb-2 text-sm"> {desc} </p>

            <div class="flex ml-5 gap-x-2 mt-auto">
                <a href={linkedin}> <img src={Linkedin} alt="linkedin" class="h-5 w-5" /> </a>
                {#if github}
                    <a href={github}> <img src={Github} alt="github" class="h-5 w-5" /> </a>
                {/if}
                {#if bsky}
                    <a href={bsky}> <img src={Bluesky} alt="bluesky" class="h-5 w-5" /> </a>
                {/if}
            </div>
            
        </div>
    </div>
</div>