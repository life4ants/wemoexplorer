<template>
	<div class="modal-content">
<!-- Header -->
		<div class="modal-header">
      <h6>{{title}}</h6>
    </div>

<!-- Body -->
    <div v-if="type !== 'alert'" class="modal-body">
      <p>{{content}}</p>
    </div>
 <!-- Footer -->
 		<div v-if="'callbackAlert' === type" class="modal-footer">
      <button type="button" id="etr" @click="callback">Ok</button>
    </div>
    <div v-else class="modal-footer">
      <button type="button" id="etr" @click="close">Ok</button>
    </div>
	</div>
</template>
<script>
	module.exports = {
		props: ['type', 'title', 'close', 'content', 'callback'],
	}
</script>