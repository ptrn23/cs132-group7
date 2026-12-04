<script>
    import Overview from "$lib/sections/Overview.svelte";
    import ResearchQuestions from "$lib/sections/ResearchQuestions.svelte";
    import DataCollection from "$lib/sections/DataCollection.svelte";
    import EDA from "$lib/sections/EDA.svelte";
    import Conclusion from "$lib/sections/Conclusion.svelte";

    import karin from "$lib/assets/karin.png";
    import lej from "$lib/assets/lej.jpg";
    import paul from "$lib/assets/paul.jpeg";
    import marco from "$lib/assets/marco.jpg";

    import MemberCard from "$lib/components/MemberCard.svelte";
    import Divider from "$lib/components/Divider.svelte";
</script>

<div class="py-5 text-ac-dark-brown">
    <div class="px-20">
        <Overview />
        <Divider />
        <ResearchQuestions />
        <Divider />
        <DataCollection />
        <Divider />
        <EDA />
        <Divider />
        <Conclusion />
        <Divider />
    </div>
    

    <section id="about" class="px-10">
        <p class="text-xl font-bold py-1.5 w-1/8 text-center px-4 bg-ac-light-pink rounded-full -rotate-3 -ml-4 -mb-3"> About Us </p>
        <div class="bg-ac-light-yellow p-5 rounded-lg">
            <div class="flex gap-x-5 pb-5">
                <MemberCard name="Marco Cantero" title="Hungry" birthday="Jul 4" pic={marco} desc="curious CS student interested in AI and collector of many hobbies!" linkedin="https://www.linkedin.com/in/marcocantero/"/>
                <MemberCard name="Carlyne Consebido" title="Overcaffeinated" birthday="Apr 21" pic={karin} desc="hii i'm karin! i like to develop and design :) in my free time, i play cozy games and watch shows!" linkedin="https://www.linkedin.com/in/carlyne-consebido/"/>
            </div>
            <div class="flex gap-x-5">
                <MemberCard name="Lejand Errol Coralde" title="Skinny Legend" birthday="May 28" pic={lej} desc="Best in Tulog. Best in LARP. Best in Sudoku. Best in Table Tennis. Best in Hairstyling... and Best student ng CVMIL :>>" linkedin="https://www.linkedin.com/in/lejand-errol-coralde/" github="https://github.com/Lejaaand"/>
                <MemberCard name="Paul Timothy Necasio" title="Now playing..." birthday="Feb 23" pic={paul} desc="hello! i’m paul :) i’m interested in web and game development, alongside my hobby of graphic design. " linkedin="https://www.linkedin.com/in/paul-timothy-necasio-626a68152/" github="https://github.com/ptrn23" bsky="https://bsky.app/profile/ptrn23.bsky.social"/>
            </div>
        </div>
    </section>
</div>