<script lang="ts">
  let page = window.location.pathname.replace(/\/$/, '') || '/'

  function go(event: MouseEvent, path: string) {
    event.preventDefault()
    window.history.pushState({}, '', path)
    page = window.location.pathname.replace(/\/$/, '') || '/'
  }

  window.addEventListener('popstate', () => {
    page = window.location.pathname.replace(/\/$/, '') || '/'
  })
</script>

<main>
  {#if page === '/contact'}
    <h1>contact</h1>

    <p>places you can find me.</p>

    <section>
      <h2>links</h2>
      <p>Discord server, Twitch, GitHub, and email.</p>
    </section>

    <div class="links">
      <a href="mailto:itzn0ahhh3@gmail.com">Email</a>
      <a href="https://discord.gg/Wr8Z8y9RWs">Discord</a>
      <a href="https://www.twitch.tv/nvexxxxx">Twitch</a>
      <a href="https://github.com/itzn0ahhh3">GitHub</a>
      <a href="/" onclick={(event) => go(event, '/')}>Back</a>
    </div>
  {:else if page === '/about'}
    <h1>about me</h1>

    <p>I am itzn0ah. I like building Discord servers, helping with Twitch communities, and making small websites.</p>

    <section>
      <h2>what I do</h2>
      <p>Discord setup, Twitch modding, server ideas, and small web projects.</p>
    </section>

    <div class="links">
      <a href="/" onclick={(event) => go(event, '/')}>Back</a>
      <a href="/projects/" onclick={(event) => go(event, '/projects/')}>Projects</a>
    </div>
  {:else if page === '/projects'}
    <h1>projects</h1>

    <p>small things I am building and planning.</p>

    <div class="project-list">
      <a class="project-item" href="/" onclick={(event) => go(event, '/')}>
        <span>
          <strong>itzn0ah.dev</strong>
          <small>My first Svelte and TypeScript website.</small>
        </span>
        <em>live</em>
      </a>

      <div class="project-item">
        <span>
          <strong>production bot</strong>
          <small>A Discord bot for streamers.</small>
        </span>
        <em>live</em>
      </div>

      <div class="project-item">
        <span>
          <strong>twitch tool</strong>
          <small>chatits type website.</small>
        </span>
        <em>5 days</em>
      </div>

      <div class="project-item">
        <span>
          <strong>undisclosable</strong>
          <small>Cannot disclose ANY details.</small>
        </span>
        <em>planned eta 1 week</em>
      </div>
    </div>

    <div class="links">
      <a href="/" onclick={(event) => go(event, '/')}>Back</a>
      <a href="/contact/" onclick={(event) => go(event, '/contact/')}>Contact</a>
    </div>
  {:else if page === '/roles'}
    <h1>roles</h1>

    <p>channels I have Twitch roles in.</p>

    <div class="roles-page">
      <div class="role-panel">
        <div class="role-head">
          <img src="/assets/twitch-mod-badge.png" alt="Mod badge" />
          <span>
            <strong>Modding</strong>
            <small>in 8 channels</small>
          </span>
        </div>
        <ul>
          <li>piaiq (10)</li>
          <li>TimmySudo</li>
          <li>ShawnSpade</li>
          <li>DeyluvJamo</li>
          <li>theyungbreaker</li>
          <li>YooAtem</li>
          <li>THEOFFICIALMP3</li>
          <li>kreak67</li>
        </ul>
      </div>

      <div class="role-panel">
        <div class="role-head">
          <img src="/assets/twitch-vip-badge.png" alt="VIP badge" />
          <span>
            <strong>VIP</strong>
            <small>in 3 channels</small>
          </span>
        </div>
        <ul>
          <li>ItsMspro</li>
          <li>ItsBr0dyy</li>
          <li>LennGoCrazy</li>
        </ul>
      </div>
    </div>

    <div class="links">
      <a href="/" onclick={(event) => go(event, '/')}>Back</a>
      <a href="/projects/" onclick={(event) => go(event, '/projects/')}>Projects</a>
    </div>
  {:else}
    <h1 class="name">itzn0ah</h1>

    <p>learning to code, making servers, and building my own corner of the web.</p>

    <section>
      <h2>right now</h2>
      <p>Discord servers and small projects.</p>
    </section>

    <div class="links">
      <a href="https://github.com/itzn0ahhh3">GitHub</a>
      <a href="https://www.twitch.tv/nvexxxxx">Twitch</a>
      <a href="https://discord.gg/Wr8Z8y9RWs">Discord</a>
      <a href="/about/" onclick={(event) => go(event, '/about/')}>About</a>
      <a href="/contact/" onclick={(event) => go(event, '/contact/')}>Contact</a>
      <a href="/projects/" onclick={(event) => go(event, '/projects/')}>Projects</a>
      <a href="/roles/" onclick={(event) => go(event, '/roles/')}>Roles</a>
    </div>

    <footer>
      made by itzn0ah - inspired by <a href="https://itsbr0dyy.dev/">itsbr0dyy</a>
    </footer>
  {/if}
</main>
