<script lang="ts" generics="T, K extends (unknown extends T ? never : keyof T)">
    let { key }: { item: T; key: K } = $props();
</script>

<p>{String(key)}</p>
