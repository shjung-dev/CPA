<template>
  <div>
    <el-table
      :data="unReturnedLoanRecords"
      style="width: 100%"
      border
      :header-cell-style="{background: '#bfffca'}"
    >
      <el-table-column label="UnReturned Loan Records">
        <el-table-column fixed prop="Loan_ID" label="Loan_ID" width="250">
        </el-table-column>
        <el-table-column
          fixed
          prop="Employee_ID"
          label="Employee_ID"
          width="235"
        >
        </el-table-column>
        <el-table-column
          fixed
          prop="Employee_Email"
          label="Employee_Email"
          width="235"
        >
        </el-table-column>
        <el-table-column
          fixed
          prop="Date_Of_Creation"
          label="Date_Of_Creation"
          width="235"
        >
        </el-table-column>
        <el-table-column
          fixed
          prop="Date_Of_Visit"
          label="Date_Of_Visit"
          width="235"
        >
        </el-table-column>
        <el-table-column
          fixed
          prop="Date_Of_Expected_Return"
          label="Date_Of_Expected_Return"
          width="235"
        >
        </el-table-column>
        <el-table-column fixed prop="Status" label="Status" width="235">
        </el-table-column>
        <el-table-column fixed label="Operations" width="235">
          <template slot-scope="scope">
            <el-button
              type="text"
              size="small"
              @click="changetoReturned(scope.$index, scope.row)"
            >
              Change to Returned
            </el-button>
          </template>
        </el-table-column>
      </el-table-column>
    </el-table>
    <el-table
      :data="returnedLoanRecords"
      style="width: 100%"
      border
      :header-cell-style="{background: '#ffbfbf'}"
    >
      <el-table-column label="Returned Loan Records">
        <el-table-column fixed prop="Loan_ID" label="Loan_ID" width="250">
        </el-table-column>
        <el-table-column
          fixed
          prop="Employee_ID"
          label="Employee_ID"
          width="235"
        >
        </el-table-column>
        <el-table-column
          fixed
          prop="Employee_Email"
          label="Employee_Email"
          width="235"
        >
        </el-table-column>
        <el-table-column
          fixed
          prop="Date_Of_Creation"
          label="Date_Of_Creation"
          width="235"
        >
        </el-table-column>
        <el-table-column
          fixed
          prop="Date_Of_Visit"
          label="Date_Of_Visit"
          width="235"
        >
        </el-table-column>
        <el-table-column
          fixed
          prop="Date_Of_Expected_Return"
          label="Date_Of_Expected_Return"
          width="235"
        >
        </el-table-column>
        <el-table-column fixed prop="Status" label="Status" width="235">
        </el-table-column>
        <el-table-column fixed label="Operations" width="235">
          <template slot-scope="scope">
            <el-button
              type="text"
              size="small"
              @click="changetoUnReturned(scope.$index, scope.row)"
            >
              Change to UnReturned
            </el-button>
          </template>
        </el-table-column>
      </el-table-column>
    </el-table>
  </div>
</template>

<script>
export default {
  data() {
    return {
      unReturnedLoanRecords: [
        {
          Loan_ID: 1,
          Employee_ID: '01423974',
          Employee_Email: 'employee1@gmail.com',
          Date_Of_Creation: 'Date1',
          Date_Of_Visit: 'Date1',
          Date_Of_Expected_Return: 'Date1',
          Status: 'NotReturned'
        },
        {
          Loan_ID: 2,
          Employee_ID: '01423974',
          Employee_Email: 'employee1@gmail.com',
          Date_Of_Creation: 'Date1',
          Date_Of_Visit: 'Date1',
          Date_Of_Expected_Return: 'Date1',
          Status: 'NotReturned'
        },
        {
          Loan_ID: 3,
          Employee_ID: '01423974',
          Employee_Email: 'employee1@gmail.com',
          Date_Of_Creation: 'Date1',
          Date_Of_Visit: 'Date1',
          Date_Of_Expected_Return: 'Date1',
          Status: 'NotReturned'
        },
        {
          Loan_ID: 4,
          Employee_ID: '01423974',
          Employee_Email: 'employee1@gmail.com',
          Date_Of_Creation: 'Date1',
          Date_Of_Visit: 'Date1',
          Date_Of_Expected_Return: 'Date1',
          Status: 'NotReturned'
        },
        {
          Loan_ID: 5,
          Employee_ID: '01423974',
          Employee_Email: 'employee1@gmail.com',
          Date_Of_Creation: 'Date1',
          Date_Of_Visit: 'Date1',
          Date_Of_Expected_Return: 'Date1',
          Status: 'NotReturned'
        }
      ],
      returnedLoanRecords: [
        {
          Loan_ID: 1,
          Employee_ID: '01423974',
          Employee_Email: 'employee1@gmail.com',
          Date_Of_Creation: 'Date1',
          Date_Of_Visit: 'Date1',
          Date_Of_Expected_Return: 'Date1',
          Status: 'Returned'
        },
        {
          Loan_ID: 2,
          Employee_ID: '01423974',
          Employee_Email: 'employee1@gmail.com',
          Date_Of_Creation: 'Date1',
          Date_Of_Visit: 'Date1',
          Date_Of_Expected_Return: 'Date1',
          Status: 'Returned'
        },
        {
          Loan_ID: 3,
          Employee_ID: '01423974',
          Employee_Email: 'employee1@gmail.com',
          Date_Of_Creation: 'Date1',
          Date_Of_Visit: 'Date1',
          Date_Of_Expected_Return: 'Date1',
          Status: 'Returned'
        },
        {
          Loan_ID: 4,
          Employee_ID: '01423974',
          Employee_Email: 'employee1@gmail.com',
          Date_Of_Creation: 'Date1',
          Date_Of_Visit: 'Date1',
          Date_Of_Expected_Return: 'Date1',
          Status: 'Returned'
        },
        {
          Loan_ID: 5,
          Employee_ID: '01423974',
          Employee_Email: 'employee1@gmail.com',
          Date_Of_Creation: 'Date1',
          Date_Of_Visit: 'Date1',
          Date_Of_Expected_Return: 'Date1',
          Status: 'Returned'
        }
      ]
    }
  },
  methods: {
    changetoReturned(index, row) {
      console.log(this.AllLoanRecords[index].Loan_ID)
      // can input the loan id for backend handling
    },
    changetoUnReturned(index, row) {
      console.log(this.AllLoanRecords[index].Loan_ID)
      // can input the loan id for backend handling
    }
  }
}
</script>

<style></style>
