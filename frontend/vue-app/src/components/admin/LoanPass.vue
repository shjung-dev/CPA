<template>
  <div v-if="accessible">
    <el-row>
      <el-col :span="12">
        <div class="block">
          <span class="demonstration">Pick a day you wish to visit </span>
          <el-date-picker
            v-model="date_of_visit"
            type="date"
            placeholder="Pick a day"
            :picker-options="pickerOptions"
            @input="onDateChange"
            format="yyyy/MM/dd"
            value-format="yyyy-MM-dd"
          >
          </el-date-picker>
        </div>
      </el-col>
      <el-col :span="12">
        <h4>Date of Visit Chosen : {{ date_of_visit }}</h4>
        <h4>Number of Passes available : {{ numberOfPassesAvailable }}</h4>
        <h2>Bookers</h2>
        <div class="scroll-bar">
          <el-row>
            <el-col :span="8" v-for="booker in bookers" :key="booker">
              <div class="booker-card">
                <el-card :body-style="{padding: '0px'}" shadow="always">
                  <div style="padding: 14px">
                    <h4>Booker name : {{ booker.name }}</h4>
                    <h4>Booker's contact info : {{ booker.contact }}</h4>
                  </div>
                </el-card>
              </div>
            </el-col>
          </el-row>
        </div>
        <!-- card -->
        <div class="form">
          <h2>Book a Loan Pass</h2>
          <el-form ref="form" :model="bookingForm" label-width="200px">
            <el-form-item label="Place to visit">
              <el-select
                v-model="bookingForm.placeOfVisit"
                placeholder="please select your place to visit"
              >
                <el-option label="Zone one" value="shanghai"></el-option>
                <el-option label="Zone two" value="beijing"></el-option>
              </el-select>
            </el-form-item>
            <el-form-item label="Number of Passes" style="width: 417px">
              <el-input v-model="bookingForm.numberOfPasses"></el-input>
            </el-form-item>
            <el-form-item label="Date of Visit" style="width: 417px">
              <el-input v-model="date_of_visit"></el-input>
            </el-form-item>
            <el-form-item>
              <el-button type="primary" @click="loanPass">Book</el-button>
            </el-form-item>
          </el-form>
        </div>
      </el-col>
    </el-row>
  </div>
</template>

<script>
import UserService from '../../services/user.service.js'
export default {
  data() {
    return {
      bookers: [
        { name: 'sanghil', contact: '82504012' },
        { name: 'sanghil', contact: '82504012' },
        { name: 'sanghil', contact: '82504012' },
        { name: 'sanghil', contact: '82504012' },
        { name: 'sanghil', contact: '82504012' },
        { name: 'sanghil', contact: '82504012' },
        { name: 'sanghil', contact: '82504012' }
      ],
      numberOfPassesAvailable: 0, // GET method to be added
      pickerOptions: {
        disabledDate(time) {
          return (
            time.getTime() < Date.now() ||
            time.getTime() > Date.now() + 86400000 * 56
            // Must have applied and booked  for loan 1day to 8weeks prior to visiting the place of interest
          )
        },
        shortcuts: [
          {
            text: 'Tomorrow',
            onClick(picker) {
              const date = new Date()
              date.setTime(date.getTime() + 3600 * 1000 * 24)
              picker.$emit('pick', date)
            }
          },
          {
            text: 'A week later',
            onClick(picker) {
              const date = new Date()
              date.setTime(date.getTime() + 3600 * 1000 * 24 * 7)
              picker.$emit('pick', date)
            }
          }
        ]
      },
      date_of_visit: '',
      bookingForm: {
        placeOfVisit: '',
        numberOfPasses: 0,
        dateOfVisit: this.date_of_visit
      },
      accessible: false
    }
  },
  methods: {
    onDateChange(val) {
      // backend method to check what passes available on that date , bookers' info retreive as well
      console.log(val)
      this.date = val
    },
    loanPass() {
      // backend method
    }
  },
  created() {
    UserService.getUserBoard().then(
      response => {
        if (response.data) {
          this.accessible = true
        }
      },
      error => {
        console.log(error.message)
      }
    )
  }
}
</script>

<style>
.booker-card {
  margin: 20px !important;
}

div.scroll-bar {
  height: 300px !important;
  overflow: scroll !important;
}
</style>
