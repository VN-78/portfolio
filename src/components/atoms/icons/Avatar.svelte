<script lang="ts">
	import { Avatar } from 'bits-ui';
	import vishwa from '$lib/assets/images/main.jpeg';
</script>

<Avatar.Root
    delayMs={200}
    class="data-[status=loaded]:border-foreground bg-muted text-muted-foreground h-fit w-fit rounded-full border text-[17px] font-medium uppercase data-[status=loading]:border-transparent"
>
    <div
      class="flex h-full w-full items-center justify-center overflow-hidden rounded-full border-4 border-transparent"
    >
        <Avatar.Image src={vishwa} alt="Vishwanaths avatar" />
        <Avatar.Fallback class="border-muted border" >VN</Avatar.Fallback>
    </div>
</Avatar.Root>
