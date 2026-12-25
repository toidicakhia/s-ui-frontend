<template>
  <v-card class="nested-card">
    <v-card-text>
      <div class="d-flex align-center justify-space-between mb-2">
        <span class="text-subtitle-2">{{ $t('objects.headers') }}</span>
        <v-chip
          color="primary"
          density="compact"
          variant="elevated"
          :aria-label="$t('actions.add')"
          @click="add_header"
        >
          <v-icon icon="mdi-plus" />
        </v-chip>
      </div>
      <v-row
        v-for="(header, index) in hdrs"
        :key="index"
      >
        <v-col
          cols="12"
          sm="6"
          md="4"
        >
          <v-text-field
            v-model="header.name"
            :label="$t('objects.key')"
            hide-details
            @input="update_key(index,$event.target.value)"
          />
        </v-col>
        <v-col
          cols="12"
          sm="6"
          md="4"
        >
          <v-text-field
            v-model="header.value"
            :label="$t('objects.value')"
            hide-details
            @input="update_value(index,$event.target.value)"
          >
            <template #append>
              <v-icon
                :aria-label="$t('actions.del')"
                color="error"
                icon="mdi-delete"
                @click="del_header(index)"
              />
            </template>
          </v-text-field>
        </v-col>
      </v-row>
    </v-card-text>
  </v-card>
</template>

<script lang="ts">
import { PropType } from 'vue'

type Header = {
  name: string
  value: string
}

// The object that owns the headers map. sing-box stores one value per key, or a
// list when a key repeats, which is what the flat rows below are folded into.
interface HeadersData {
  headers?: Record<string, string | string[]>
}

export default {
  props: {
    // Transports, protocols, DNS servers and HTTP clients all bind here, so the
    // prop asks only for an object and the narrowing happens below.
    data: { type: Object as PropType<object>, required: true }
  },
  data() {
    return {}
  },
  computed: {
    // Narrow once, since no caller hands over a type the template checker could
    // follow. The computed returns the same object, so edits reach the parent.
    target(): HeadersData { return <HeadersData>this.$props.data },
    hdrs: {
      get() :Header[] {
        let headers: Header[] = []
        const h = this.target.headers
        if (h) {
          Object.keys(h).forEach(key => {
            const value = h[key]
            if (Array.isArray(value)){
              value.forEach((v:string) => headers.push({ name: key, value: v }))
            } else {
              headers.push({ name: key, value: value })
            }
          })
        }
        return headers
      },
      set(v:Header[]) {
        if (v.length>0) {
          let headers: Record<string, string | string[]> = {}
          v.forEach((h:Header) => {
            const current = headers[h.name]
            if (Object.hasOwn(headers, h.name)) {
              if (Array.isArray(current)) {
                current.push(h.value)
              } else {
                headers[h.name] = [current, h.value]
              }
            } else {
              headers[h.name] = h.value
            }
          })
          this.target.headers = headers
        } else {
          this.target.headers = undefined
        }
      }
    }
  },
  methods: {
    add_header() {
      this.hdrs = [...this.hdrs, {name: "Host", value: ""}]
    },
    del_header(i:number) {
      let h = this.hdrs
      h.splice(i,1)
      this.hdrs = h
    },
    update_key(i:number,k:string) {
      let h = this.hdrs
      h[i].name = k
      this.hdrs = h
    },
    update_value(i:number,v:string) {
      let h = this.hdrs
      h[i].value = v
      this.hdrs = h
    },
  }
}
</script>