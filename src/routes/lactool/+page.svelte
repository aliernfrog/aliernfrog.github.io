<script>
  import BottomSpacer from "$lib/ui/components/BottomSpacer.svelte";
  import FilledButton from "$lib/ui/components/FilledButton.svelte";
  import FancyTopBar from "$lib/ui/widgets/FancyTopBar.svelte";
  import GitHubRepo from "$lib/ui/widgets/GitHubRepo.svelte";
  
  const downloadLink = "https://github.com/aliernfrog/lac-tool/releases/latest/download/lactool.apk";
  const source = "aliernfrog/lac-tool";
  const minSdk21Version = {
    name: "v4.2.4",
    link: "https://github.com/aliernfrog/lac-tool/releases/download/v4.2.4/lactool.apk"
  }
  
  const legacyDownloadLink = "https://github.com/aliernfrog/lac-tool-legacy/releases/latest/download/lactool-legacy.apk";
  const legacySource = "aliernfrog/lac-tool-legacy";
  
  const lacLink = "https://play.google.com/store/apps/details?id=com.MA.LAC";
</script>

<FancyTopBar
  title="LAC Tool"
  icon="icons/projects/lactool.png"
  description="Easily manage LAC maps, wallpapers and screenshots"
  showHomeButton
  colors={[ "#1f2d41", "#6c7b81" ]}>
  <div style:margin-top="12px" style:text-align="right">
    <a href={downloadLink}>
      <FilledButton
        label="Download"
        icon="icons/download.svg" />
    </a><br />
    <div style:margin-top="4px">
      <p1 style:font-size="0.7rem">
        At least Android 7 is required<br>
        For Android 5 and 6: <a class="fancya" href={minSdk21Version.link}>{minSdk21Version.name}</a><br>
        For Android 4.3 and 4.4: <a class="fancya" href={legacyDownloadLink}>LAC Tool Legacy</a>
      </p1>
    </div>
  </div>
</FancyTopBar>

<div style:margin-top="24px" />

<div style:text-align="center">
  <p1 style:font-size="1.1rem">
    Import, share and merge <a class="fancya" href={lacLink}>LAC</a> maps; set wallpaper for the in-game cellphone, view in-game screenshots in a gallery view and much more
  </p1><br />
  <p1 style:font-size="1.3rem">
    All in a single app!
  </p1><br />
  <img
    alt="LAC Tool screenshot (dark)"
    src="https://raw.githubusercontent.com/aliernfrog/lac-tool/refs/heads/main/images/maps.jpg"
    style:margin-top="16px"
    style:width="150px"
    style:text-align="center">
  <img
    alt="LAC Tool screenshot (light)"
    src="https://raw.githubusercontent.com/aliernfrog/lac-tool/refs/heads/main/images/maps_light.jpg"
    style:width="150px"
    style="margin-left: 16px;">
</div>

<h1 style:text-align="center">⭐ Feature overview</h1>
<ul>
  <li>📥 Import, export and share maps</li>
  <li>🏷️ Edit roles, options and filter objects of maps</li>
  <li>🔀 Merge multiple maps into one</li>
  <li>📱 Set custom wallpaper for the in-game cellphone</li>
  <li>📷 View screenshots taken using the in-game cellphone</li>
  <li>🎨 Material You Expressive design</li>
  <li>🌐 Multiple language support (translate on <a class="fancya" href="https://crowdin.com/project/lac-tool">Crowdin</a>)</li>
</ul>

<div style:margin-top="16px" />

<h1 style:text-align="center">GitHub repositories</h1>
{#each [ source, legacySource ] as repo}
  <div style:margin-top="16px">
    <GitHubRepo repo={repo} />
  </div>
{/each}

<BottomSpacer />