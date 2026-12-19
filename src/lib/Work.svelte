<script lang="ts">
  import { createEventDispatcher } from "svelte";
  import ProjectCard from "./ProjectCard.svelte";
  import Carousel from "./Carousel.svelte";
  import SectionHeading from "./SectionHeading.svelte";

  const dispatch = createEventDispatcher();

  function openModal(projectId: string) {
    dispatch("openModal", projectId);
  }
</script>

<section id="projects" class="work-section">
  <div class="work-container">
    <SectionHeading
      kicker="Level select"
      title="Recent projects"
      color="teal"
    />
    <Carousel label="Recent projects">
      <ProjectCard
        projectId="docchain"
        image="/img/docchain-social-card.jpg"
        title="Doc Chain"
        subtitle="Quality management for regulated manufacturers"
        description="Document control, change control, quality events, and CAPA, with Part 11 electronic signatures. Every record is written to a hash-chained, post-quantum ledger, so you can prove nothing was changed after the fact."
        techStack={["react", "typescript", "supabase", "playwright"]}
        on:click={() => openModal("docchain")}
      />

      <ProjectCard
        projectId="lockbox-and-keychain"
        image="/img/adhoc-lockbox-keychain-cover.png"
        title="Lockbox + Keychain"
        subtitle="Secrets store + key management service"
        description="Two products that work together or on their own. Lockbox keeps an app's secrets, API keys, and config encrypted until it needs them at run time. Keychain holds the keys that protect those secrets, rooted in AWS KMS, and never lets them leave."
        techStack={["nodejs", "docker", "aws KMS", "react"]}
        on:click={() => openModal("lockbox-and-keychain")}
      />

      <ProjectCard
        projectId="verify"
        image="/img/ad-hoc-verify-promocard.png"
        imgClass="img-contain"
        title="Ad-Hoc Verify"
        subtitle="Verification-as-a-Service"
        description="Send someone a link, they scan an ID and snap a selfie, and you get a verified result in seconds. Liveness checks and face matching run entirely in the browser, and the certificate is anchored on-chain so it can't be quietly altered later."
        techStack={["svelte", "mediapipe", "openai", "algorand"]}
        on:click={() => openModal("verify")}
      />

      <!-- removed example as its a bit redundent with featured "Ad-Hoc Verify" project -->
      <!--
      <ProjectCard
        projectId="vision"
        image="/img/face-license-capture.jpg"
        title="Ad-Hoc Vision"
        subtitle="Facial recognition prototype"
        description="Browser-based motion tracking, face matching, and photo-ID reading. Everything runs client-side as 128-dimension vector embeddings — no raw images stored."
        techStack={["svelte", "mediapipe", "openai", "supabase"]}
        on:click={() => openModal("vision")}
      />
      -->

      <ProjectCard
        projectId="analytics"
        image="/img/ad-hoc-analytics.png"
        imgClass="img-contain"
        title="Ad-Hoc Analytics"
        subtitle="Privacy-first traffic stats"
        description="Real-time visits, top pages, and link activity without cookies or a big-tech dependency. It installs with one script tag, and the data stays yours."
        techStack={["react", "typescript", "supabase"]}
        on:click={() => openModal("analytics")}
      />

      <ProjectCard
        projectId="humblee"
        image="/img/CMS-editor-seo.png"
        imgClass="img-contain"
        title="Humblee"
        subtitle="PHP framework & CMS"
        description="A lightweight MVC framework with a full CMS built in (visual page editor, unlimited revision history, and role-based access), so developers get a clean foundation without fighting a plugin ecosystem."
        techStack={["php", "mysql", "svelte", "typescript"]}
        on:click={() => openModal("humblee")}
      />

      <ProjectCard
        projectId="api"
        image="/img/node1-postman-get-token.png"
        title="Node1 API"
        subtitle="Secure, modular API framework"
        description="A Node and TypeScript foundation with JWT auth, role-based access, encrypted key storage, and real logging. It's the kind of backend I wish I inherited more often: one you can actually read."
        techStack={["nodejs", "typescript", "vite"]}
        on:click={() => openModal("api")}
      />

      <ProjectCard
        projectId="hodl"
        image="/img/hodl-homepage.png"
        imgClass="img-contain"
        title="ALGO Hodl"
        subtitle="Trustless P2P trading"
        description="Peer-to-peer crypto trades executed through Algorand smart-contract escrows, with encrypted wallet auth and live pricing. Every action is verifiable on-chain, so neither side has to trust a middleman (or each other)."
        techStack={["algorand", "svelte", "walletconnect"]}
        on:click={() => openModal("hodl")}
      />
    </Carousel>
  </div>
</section>

<style>
  .work-section {
    border-top: 4px solid var(--arcade-border);
  }
  .work-container {
    max-width: 1180px;
    margin: 0 auto;
    padding: 78px 24px;
  }
</style>
