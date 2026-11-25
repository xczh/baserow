<template>
  <div>
    <!-- Small screen: Chips + popovers -->
    <div v-if="small" class="service-form__filter-buttons">
      <span class="service-form__filter-title">{{
        $t('serviceRefinementForms.refinements')
      }}</span>
      <div class="service-form__refinement-chips">
        <!-- Group Chip -->
        <Chips
          v-if="showGroup"
          ref="groupContextLink"
          type="button"
          size="small"
          class="service-form__refinement-chip"
          icon="iconoir-group"
          :active="hasActiveGroups"
          :class="{
            'service-form__refinement-chip--active': hasActiveGroups,
            'service-form__refinement-chip--open': openPopover === 'group',
          }"
          @click="openContextWithContent('group', $refs.groupContextLink.$el)"
        >
          <span>{{ groupTitle }}</span>
        </Chips>

        <!-- Filter Chip -->
        <Chips
          v-if="showFilter"
          ref="filterContextLink"
          type="button"
          size="small"
          class="service-form__refinement-chip"
          icon="iconoir-filter"
          :active="hasActiveFilters"
          :class="{
            'service-form__refinement-chip--active': hasActiveFilters,
            'service-form__refinement-chip--open': openPopover === 'filter',
          }"
          @click="openContextWithContent('filter', $refs.filterContextLink.$el)"
        >
          <span>{{
            $t('serviceRefinementForms.filterTabTitle', { count: 0 })
          }}</span>
          <span v-if="hasActiveFilters" class="service-form__refinement-count">
            {{ filterCount }}
          </span>
        </Chips>

        <!-- Sort Chip -->
        <Chips
          v-if="showSort"
          ref="sortContextLink"
          type="button"
          size="small"
          class="service-form__refinement-chip"
          icon="iconoir-sort"
          :active="hasActiveSorts"
          :class="{
            'service-form__refinement-chip--active': hasActiveSorts,
            'service-form__refinement-chip--open': openPopover === 'sort',
          }"
          @click="openContextWithContent('sort', $refs.sortContextLink.$el)"
        >
          <span>{{
            $t('serviceRefinementForms.sortTabTitle', { count: 0 })
          }}</span>
          <span v-if="hasActiveSorts" class="service-form__refinement-count">
            {{ sortCount }}
          </span>
        </Chips>

        <!-- Search Chip -->
        <Chips
          v-if="showSearch"
          ref="searchContextLink"
          type="button"
          size="small"
          class="service-form__refinement-chip"
          icon="iconoir-search"
          :active="hasActiveSearch"
          :class="{
            'service-form__refinement-chip--active': hasActiveSearch,
            'service-form__refinement-chip--open': openPopover === 'search',
          }"
          @click="openContextWithContent('search', $refs.searchContextLink.$el)"
        >
          <span>{{
            $t('serviceRefinementForms.searchTabTitle', { count: 0 })
          }}</span>
          <span v-if="hasActiveSearch" class="service-form__refinement-count">
            1
          </span>
        </Chips>
      </div>

      <!-- Additional Content Slot -->
      <slot name="additional-buttons"></slot>

      <!-- Filter Popover -->
      <Context
        v-if="showFilter"
        ref="filterContext"
        class="service-form__context service-form__context--filter"
        overflow-scroll
        max-height-if-outside-viewport
        @shown="openPopover = 'filter'"
        @hidden="onPopoverHidden('filter')"
      >
        <div class="service-form__popover-header">
          <div class="service-form__popover-title">
            {{ $t('serviceRefinementForms.filterPopoverTitle') }}
          </div>
          <div class="service-form__popover-description">
            {{ $t('serviceRefinementForms.filterPopoverDescription') }}
          </div>
        </div>
        <div class="service-form__popover-body">
          <div v-if="!hasAnyFilters" class="service-form__popover-empty">
            <span class="service-form__popover-empty-icon">
              <i class="iconoir-filter"></i>
            </span>
            <div class="service-form__popover-empty-title">
              {{ $t('serviceRefinementForms.noFiltersTitle') }}
            </div>
            <div class="service-form__popover-empty-description">
              {{
                values.table_id
                  ? $t('serviceRefinementForms.noFiltersDescription')
                  : $t('serviceRefinementForms.noTableChosenForFiltering')
              }}
            </div>
          </div>
          <LocalBaserowTableServiceConditionalForm
            v-if="values.table_id"
            v-model="values.filters"
            v-model:filter-groups="values.filter_groups"
            v-model:filter-type="values.filter_type"
            :fields="tableFields"
            :show-empty-state="false"
          />
          <slot v-if="values.table_id" name="after-filter-form" />
        </div>
      </Context>

      <!-- Group Popover -->
      <Context
        v-if="showGroup"
        ref="groupContext"
        class="service-form__context service-form__context--group"
        overflow-scroll
        max-height-if-outside-viewport
        @shown="openPopover = 'group'"
        @hidden="onPopoverHidden('group')"
      >
        <div class="service-form__popover-header">
          <div class="service-form__popover-title">
            {{ $t('serviceRefinementForms.groupPopoverTitle') }}
          </div>
        </div>
        <div class="service-form__popover-body">
          <slot name="group-form"></slot>
          <p v-if="!values.table_id">
            {{ $t('serviceRefinementForms.noTableChosenForGrouping') }}
          </p>
        </div>
      </Context>

      <!-- Sort Popover -->
      <Context
        v-if="showSort"
        ref="sortContext"
        class="service-form__context service-form__context--sort"
        overflow-scroll
        max-height-if-outside-viewport
        @shown="openPopover = 'sort'"
        @hidden="onPopoverHidden('sort')"
      >
        <div class="service-form__popover-header">
          <div class="service-form__popover-title">
            {{ $t('serviceRefinementForms.sortPopoverTitle') }}
          </div>
          <div class="service-form__popover-description">
            {{ $t('serviceRefinementForms.sortPopoverDescription') }}
          </div>
        </div>
        <div class="service-form__popover-body">
          <!-- A caller's own sort form, like a chart's, has its own empty choice. -->
          <div
            v-if="!hasActiveSorts && !$slots['sort-form']"
            class="service-form__popover-empty"
          >
            <span class="service-form__popover-empty-icon">
              <i class="iconoir-sort"></i>
            </span>
            <div class="service-form__popover-empty-title">
              {{ $t('serviceRefinementForms.noSortsTitle') }}
            </div>
            <div class="service-form__popover-empty-description">
              {{
                values.table_id
                  ? $t('serviceRefinementForms.noSortsDescription')
                  : $t('serviceRefinementForms.noTableChosenForSorting')
              }}
            </div>
          </div>
          <slot name="sort-form">
            <LocalBaserowTableServiceSortForm
              v-if="values.table_id"
              v-model="values.sortings"
              :fields="tableFields"
              :show-empty-state="false"
            />
          </slot>
        </div>
      </Context>

      <!-- Search Popover -->
      <Context
        v-if="showSearch"
        ref="searchContext"
        class="service-form__context service-form__context--search"
        overflow-scroll
        max-height-if-outside-viewport
        @shown="openPopover = 'search'"
        @hidden="onPopoverHidden('search')"
      >
        <div class="service-form__popover-header">
          <div class="service-form__popover-title">
            {{ $t('serviceRefinementForms.searchPopoverTitle') }}
          </div>
          <div class="service-form__popover-description">
            {{ $t('serviceRefinementForms.searchPopoverDescription') }}
          </div>
        </div>
        <div class="service-form__popover-body">
          <InjectedFormulaInput
            v-model="values.search_query"
            small
            :placeholder="$t('serviceRefinementForms.searchFieldPlaceHolder')"
          />
        </div>
      </Context>
    </div>

    <!-- Large screen: Tabs -->
    <div v-if="!small" class="row">
      <div class="col col-12">
        <Tabs>
          <slot name="leading-tabs"></slot>
          <Tab
            v-if="showGroup"
            :title="$t('serviceRefinementForms.groupTabTitle', { count: 0 })"
            class="service-form__group-form-tab"
          >
            <slot name="group-form"></slot>
            <p v-if="!values.table_id">
              {{ $t('serviceRefinementForms.noTableChosenForGrouping') }}
            </p>
          </Tab>
          <Tab
            v-if="showFilter"
            :title="$t('serviceRefinementForms.filterTabTitle', { count: 0 })"
            class="service-form__condition-form-tab"
          >
            <LocalBaserowTableServiceConditionalForm
              v-if="values.table_id"
              v-model="values.filters"
              v-model:filter-groups="values.filter_groups"
              v-model:filter-type="values.filter_type"
              :fields="tableFields"
            />
            <slot v-if="values.table_id" name="after-filter-form" />
            <p v-if="!values.table_id">
              {{ $t('serviceRefinementForms.noTableChosenForFiltering') }}
            </p>
          </Tab>
          <Tab
            v-if="showSort"
            :title="$t('serviceRefinementForms.sortTabTitle', { count: 0 })"
            class="service-form__sort-form-tab"
          >
            <slot name="sort-form">
              <LocalBaserowTableServiceSortForm
                v-if="values.table_id"
                v-model="values.sortings"
                :fields="tableFields"
              />
            </slot>
            <p v-if="!values.table_id">
              {{ $t('serviceRefinementForms.noTableChosenForSorting') }}
            </p>
          </Tab>
          <Tab
            v-if="showSearch"
            :title="$t('serviceRefinementForms.searchTabTitle', { count: 0 })"
            class="service-form__search-form-tab"
          >
            <FormGroup>
              <InjectedFormulaInput
                v-model="values.search_query"
                :placeholder="
                  $t('serviceRefinementForms.searchFieldPlaceHolder')
                "
              />
            </FormGroup>
          </Tab>
          <!-- Additional Tab Content Slot -->
          <slot name="additional-tabs"></slot>
        </Tabs>
      </div>
    </div>
  </div>
</template>

<script>
import Context from '@baserow/modules/core/components/Context'
import LocalBaserowTableServiceConditionalForm from '@baserow/modules/integrations/localBaserow/components/services/LocalBaserowTableServiceConditionalForm'
import LocalBaserowTableServiceSortForm from '@baserow/modules/integrations/localBaserow/components/services/LocalBaserowTableServiceSortForm'
import InjectedFormulaInput from '@baserow/modules/core/components/formula/InjectedFormulaInput'
import Tabs from '@baserow/modules/core/components/Tabs'
import Tab from '@baserow/modules/core/components/Tab'
import FormGroup from '@baserow/modules/core/components/FormGroup'

export default {
  name: 'ServiceRefinementForms',
  components: {
    Context,
    LocalBaserowTableServiceConditionalForm,
    LocalBaserowTableServiceSortForm,
    InjectedFormulaInput,
    Tabs,
    Tab,
    FormGroup,
  },
  inject: {
    // Open each refinement below its button, instead of to its left as in the
    // sidebar, where there is no room on the right.
    refinementsBelowButtons: { default: false },
  },
  props: {
    values: {
      type: Object,
      required: true,
    },
    tableFields: {
      type: Array,
      required: true,
    },
    small: {
      type: Boolean,
      required: true,
    },
    showFilter: {
      type: Boolean,
      default: false,
    },
    showSort: {
      type: Boolean,
      default: false,
    },
    showGroup: {
      type: Boolean,
      default: false,
    },
    showSearch: {
      type: Boolean,
      default: false,
    },
    filterCountOverride: {
      type: Number,
      required: false,
      default: null,
    },
    sortCountOverride: {
      type: Number,
      required: false,
      default: null,
    },
    groupCountOverride: {
      type: Number,
      required: false,
      default: null,
    },
    groupTitleOverride: {
      type: String,
      required: false,
      default: null,
    },
  },
  data() {
    return {
      // The refinement whose popover is open, so its chip can show it.
      openPopover: null,
    }
  },
  computed: {
    filterCount() {
      if (this.filterCountOverride !== null) {
        return this.filterCountOverride
      }
      return this.values.filters ? this.values.filters.length : 0
    },
    sortCount() {
      if (this.sortCountOverride !== null) {
        return this.sortCountOverride
      }
      return this.values.sortings ? this.values.sortings.length : 0
    },
    groupTitle() {
      if (this.groupTitleOverride !== null) {
        return this.groupTitleOverride
      }
      return this.$t(
        'serviceRefinementForms.groupTabTitle',
        { count: this.groupCount },
        this.groupCount
      )
    },
    groupCount() {
      if (this.groupCountOverride !== null) {
        return this.groupCountOverride
      }
      return this.values.group_bys ? this.values.group_bys.length : 0
    },
    hasActiveFilters() {
      return this.filterCount > 0
    },
    hasActiveSorts() {
      return this.sortCount > 0
    },
    hasActiveGroups() {
      return this.groupCount > 0
    },
    hasAnyFilters() {
      return (
        this.filterCount > 0 || (this.values.filter_groups?.length ?? 0) > 0
      )
    },
    hasActiveSearch() {
      return (
        this.values.search_query &&
        this.values.search_query.formula.trim().length > 0
      )
    },
  },
  methods: {
    getContextHorizontalOffset(contentType) {
      // Calculate horizontal offset based on context width
      switch (contentType) {
        case 'search':
        case 'sort':
          return -360
        case 'group':
          return -320
        case 'filter':
          return -460
        default:
          return 0
      }
    },
    onPopoverHidden(contentType) {
      // Another popover may already have opened by the time this one hides.
      if (this.openPopover === contentType) {
        this.openPopover = null
      }
    },
    openContextWithContent(contentType, targetElement) {
      const contextRef = `${contentType}Context`
      if (this.refinementsBelowButtons) {
        this.$refs[contextRef].toggle(targetElement, 'bottom', 'left', 4, 0)
        return
      }
      const horizontalOffset = this.getContextHorizontalOffset(contentType)
      this.$refs[contextRef].toggle(
        targetElement,
        'bottom',
        'left',
        -32,
        horizontalOffset - 30
      )
    },
  },
}
</script>
