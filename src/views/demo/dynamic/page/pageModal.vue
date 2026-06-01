<template>
  <BasicModal
    centered
    v-bind="$attrs"
    @register="registerModal"
    :title="getTitle"
    @ok="handleSubmit"
  >
    <BasicForm
      ref="BasicForm"
      :labelWidth="100"
      :schemas="schemas"
      :showActionButtonGroup="false"
      @submit="handleSubmitForm"
    />
  </BasicModal>
</template>
<script lang="ts">
import { defineComponent, ref, reactive, toRefs, computed, unref, nextTick } from 'vue';
import { useRoute, useRouter } from 'vue-router';
import { BasicModal, useModalInner } from '/@/components/Modal';
import { BasicForm, useForm } from '/@/components/Form/index';
import {
  getGeneralConfigList,
  getGeneralDataList,
  addGeneralData,
  editGeneralData,
  delGeneralData,
} from '/@/api/demo/system';
import { columns, formSchema } from './data';
import { getDeptList } from '/@/api/demo/system';
import { operationApi } from '/@/utils/event/operation';
import { message } from 'ant-design-vue';
import { json } from 'stream/consumers';
import { USER_INFO_KEY } from '/@/enums/cacheEnum';
import { Persistent } from '/@/utils/cache/persistent';

export default defineComponent({
  name: 'DeptModal',
  components: { BasicModal, BasicForm },
  emits: ['success', 'register'],
  props: {
    configObj: {
      type: Object,
      default: {},
    },
    classifys: {
      type: Object,
      default: {},
    },
    name: {
      type: String,
      default: '',
    },
  },
  setup(props, { emit }) {
    const BasicForm = ref(null);
    const isUpdate = ref(true);
    const route = useRoute();
    const state = reactive({
      schemas: [],
    });
    const userId = ref('');
    const pageId = ref('');

    (() => {
      userId.value = Persistent.getLocal(USER_INFO_KEY)?.id;
      setTimeout(() => {
        state.schemas = formSchema(props.configObj, props.classifys);
      }, 1000);
    })();

    const [registerModal, { setModalProps, closeModal }] = useModalInner(async (data) => {
      console.log(data, "data");
      setModalProps({ confirmLoading: false });
      pageId.value = data?.id;
      isUpdate.value = !!data?.isUpdate;
      
      // 先重置表单，清除之前的数据
      if (BasicForm.value) {
        BasicForm.value.resetFields();
      }
      
      // 重新生成 schemas，避免引用之前的数据
      const newSchemas = formSchema(props.configObj, props.classifys, props.name).map((item) => {
        const newItem = { ...item };
        if (unref(isUpdate)) {
          switch (newItem.component) {
            case 'Switch':
              newItem.defaultValue = data.record[newItem.field] == '1';
              break;
            case 'RangePicker':
            case 'CheckboxGroup':
              newItem.defaultValue =
                data.record[newItem.field] != '' ? data.record[newItem.field].split(',') : '';
              break;
            default:
              newItem.defaultValue = data.record[newItem.field];
              break;
          }
        } else {
          switch (newItem.component) {
            case 'Switch':
              newItem.defaultValue = newItem.componentProps?.options?.[0]?.value == '1';
              break;
            case 'RangePicker':
            case 'CheckboxGroup':
              newItem.defaultValue = '';
              break;
            default:
              newItem.defaultValue = newItem.componentProps?.options?.[0]?.value;
              break;
          }
        }
        return newItem;
      });
      
      state.schemas = newSchemas;
      
      // 等待 DOM 更新后再设置表单值
      await nextTick();
      if (BasicForm.value && unref(isUpdate)) {
        const formValues = {};
        newSchemas.forEach((item) => {
          formValues[item.field] = item.defaultValue;
        });
        BasicForm.value.setFieldsValue(formValues);
      }
    });

    const getTitle = computed(() => (!unref(isUpdate) ? '新增' : '编辑'));

    async function handleSubmit() {
      BasicForm.value.submit();
    }

    async function handleSubmitForm(values) {
      console.log(values, "values");
      try {
        Object.keys(values).forEach((item) => {
          if (values[item] instanceof Array) {
            values[item] = values[item].join(',');
          }
        });

        const params = {
          user_id: userId.value,
          menu_id: route.query.menu_id,
          ...values,
        };

        operationApi('addOredit', params, {
          id: pageId.value,
          addAction: addGeneralData,
          editAction: editGeneralData,
        }).then(() => {
          closeModal();
          emit('success');
        });
      } finally {
      }
    }

    return {
      ...toRefs(state),
      BasicForm,
      registerModal,
      getTitle,
      handleSubmit,
      handleSubmitForm,
    };
  },
});
</script>