<template>
  <div class="bg-light min-vh-100 d-flex flex-row align-items-center" style="background-color: aliceblue!important;">
    <CContainer>
      <CRow class="justify-content-between align-items-center">
        <CCol :md="6">
          <img class="bg-image w-100" src="@/assets/images/imageLogin.png" alt="Sign Up">
        </CCol>
        <CCol :md="6">
          <CCardGroup>
            <CCard class="p-4">
              <CCardBody>
                <CForm>
                  <h1>Register</h1>
                  <p class="text-medium-emphasis">Create your account</p>
                  <CInputGroup class="mb-3">
                    <CInputGroupText>
                      <CIcon icon="cil-user" />
                    </CInputGroupText>
                    <CFormInput placeholder="Full Name" v-model="fullname" />
                  </CInputGroup>
                  <CInputGroup class="mb-3">
                    <CInputGroupText>
                      <CIcon icon="cil-badge" />
                    </CInputGroupText>
                    <CFormInput placeholder="No. Reg" v-model="noreg" />
                  </CInputGroup>
                  <CInputGroup class="mb-3">
                    <CInputGroupText>
                      <CIcon icon="cil-phone" />
                    </CInputGroupText>
                    <CFormInput placeholder="Phone Number (optional)" v-model="phone_number" />
                  </CInputGroup>
                  <CInputGroup class="mb-3">
                    <CInputGroupText>
                      <CIcon icon="cil-group" />
                    </CInputGroupText>
                    <CFormSelect v-model="group_id">
                      <option value="" disabled selected>Select Group</option>
                      <option v-for="grp in groups" :key="grp.uuid" :value="grp.uuid">
                        {{ grp.group_nm }}
                      </option>
                    </CFormSelect>
                  </CInputGroup>
                  <CInputGroup class="mb-3">
                    <CInputGroupText>
                      <CIcon icon="cil-factory" />
                    </CInputGroupText>
                    <CFormSelect v-model="line_id">
                      <option value="" disabled selected>Select Line</option>
                      <option v-for="ln in lines" :key="ln.uuid" :value="ln.uuid">
                        {{ ln.line_nm }}
                      </option>
                    </CFormSelect>
                  </CInputGroup>
                  <CInputGroup class="mb-3">
                    <CInputGroupText>
                      <CIcon icon="cil-lock-locked" />
                    </CInputGroupText>
                    <CFormInput type="password" v-model="password" placeholder="Password"
                      autocomplete="new-password" />
                  </CInputGroup>
                  <CInputGroup class="mb-4">
                    <CInputGroupText>
                      <CIcon icon="cil-lock-locked" />
                    </CInputGroupText>
                    <CFormInput type="password" v-model="confirmPassword" placeholder="Confirm Password"
                      autocomplete="new-password" />
                  </CInputGroup>
                  <CRow>
                    <CCol :xs="6">
                      <CButton @click="register()" color="primary" class="px-4">
                        Register
                      </CButton>
                    </CCol>
                    <CCol :xs="6" class="text-end">
                      <CButton @click="goToLogin()" color="link" class="px-0">
                        Already have an account? Login
                      </CButton>
                    </CCol>
                  </CRow>
                </CForm>
              </CCardBody>
            </CCard>
          </CCardGroup>
          <CAlert v-if="isError" color="danger" class="mt-3">
            <CIcon icon="cil-warning" class="flex-shrink-0 me-2" width="24" height="24" />{{ errMsg }}
          </CAlert>
        </CCol>
      </CRow>
    </CContainer>
  </div>
</template>

<script>
import Swal from 'sweetalert2'
import ApiService from '@/store/api.service'

export default {
  name: 'Register',
  data() {
    return {
      fullname: null,
      noreg: null,
      phone_number: null,
      group_id: '',
      line_id: '',
      password: null,
      confirmPassword: null,
      isError: false,
      errMsg: null,
      groups: [],
      lines: [],
    }
  },
  mounted() {
    this.fetchGroups()
    this.fetchLines()
  },
  methods: {
    async fetchGroups() {
      try {
        ApiService.init()
        const { data } = await ApiService.get('register/groups')
        if (data && data.data) {
          this.groups = data.data
        }
      } catch (error) {
        console.log('Failed to fetch groups', error)
      }
    },
    async fetchLines() {
      try {
        ApiService.init()
        const { data } = await ApiService.get('register/lines')
        if (data && data.data) {
          this.lines = data.data
        }
      } catch (error) {
        console.log('Failed to fetch lines', error)
      }
    },
    goToLogin() {
      this.$router.push({ name: 'Login' })
    },
    async register() {
      this.isError = false

      // Validations
      if (!this.fullname || !this.noreg || !this.password || !this.confirmPassword) {
        this.isError = true
        this.errMsg = 'Please fill in all required fields'
        return
      }
      if (!this.group_id) {
        this.isError = true
        this.errMsg = 'Please select a group'
        return
      }
      if (!this.line_id) {
        this.isError = true
        this.errMsg = 'Please select a line'
        return
      }
      if (this.password !== this.confirmPassword) {
        this.isError = true
        this.errMsg = 'Password and Confirm Password do not match'
        return
      }
      if (this.password.length < 6) {
        this.isError = true
        this.errMsg = 'Password must be at least 6 characters'
        return
      }

      Swal.showLoading()
      try {
        ApiService.init()
        await ApiService.post('register', {
          fullname: this.fullname,
          noreg: this.noreg,
          phone_number: this.phone_number,
          group_id: this.group_id,
          line_id: this.line_id,
          password: this.password,
        })

        Swal.fire(
          'Registration Successful!',
          'Your account has been created. Please wait for admin to activate your account.',
          'success'
        ).then(() => {
          this.$router.push({ name: 'Login' })
        })
      } catch (error) {
        console.log(error)
        this.isError = true
        this.errMsg = error?.response?.data?.message || error?.data?.message || 'Registration failed. Please try again.'
        Swal.fire('Registration Failed', this.errMsg, 'error')
      }
    },
  },
}
</script>
