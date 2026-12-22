# Three interactions in one responsive iframe

[Try the studio demos](https://wearenextgen.io/interactive-design) on Next Gen Creative Systems’ site, or [open just the interactive panel](https://wearenextgen.github.io/nextgen-interactive-embeds/interactive/).

The panel switches between an artwork review, a three-screen invitation and a playable browser game. The review changes local demo state only. The invitation uses a fictional guest. In the game, use the on-screen arrows or your keyboard to collect 20 cherries in 40 seconds.

## Keeping the next section in the right place

The invitation and the arcade cabinet need different amounts of room, especially when copy wraps on phones. A fixed height leaves a gap on short panels and can cut off controls on tall ones. In [the panel source](interactive/index.html), a ResizeObserver watches the content wrapper and sends its rounded height to the parent whenever that height changes.

Here is a minimal host page example. The listener is installed before the frame loads. It checks which window sent the message as well as which site hosted it, since several demos can share a host. The initial height leaves a scrollable fallback if no message arrives.

```html
<iframe id="studio-demo" title="Artwork review, invitation and arcade demos"
  style="display:block;width:100%;height:640px;border:0"></iframe>
<script>
  const frame = document.getElementById("studio-demo");
  const demo = new URL("https://wearenextgen.github.io/nextgen-interactive-embeds/interactive/");
  window.addEventListener("message", (event) => {
    if (event.source !== frame.contentWindow || event.origin !== demo.origin) return;
    const data = event.data;
    if (data?.ngEmbed !== "sampler" || !Number.isInteger(data.height)) return;
    if (data.height < 180 || data.height > 2500) return;
    frame.style.height = data.height + "px";
  });
  frame.src = demo.href;
</script>
```

For your own panel, measure a content wrapper that can shrink when a tab closes. A wrapper with a minimum height of 100vh can hold the iframe open at its previous height. Send only the height and panel identifier. Keep form inputs and guest information out of resize messages.

## Check the result

1. Place a normal paragraph below the frame. At a narrow width, switch through all three tabs. The paragraph should follow the final control without covering it.
2. With a tab focused, use the arrow keys to change panels. Home and End select the first and last tab.
3. Switch between the game and the invitation, rotate the phone and check again after fonts and images load.
4. Open the panel on its own and check that each project enquiry opens the studio contact page.

The example demonstrates the sizing technique. Client artwork, names and game assets remain with their respective owners.
