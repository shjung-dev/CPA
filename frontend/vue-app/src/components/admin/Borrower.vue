<template>
  <div>
    <div>
      <el-table
        :data="activeEmployee"
        style="width: 100%"
        border
        :default-sort="{prop: 'Employee_ID', order: ''}"
        :header-cell-style="{background: '#bfffca'}"
      >
        <el-table-column
          label="Active Employee Accounts"
          row-class-name="myrow"
        >
          <el-table-column
            fixed
            prop="Employee_ID"
            label="Employee ID"
            sortable
          >
          </el-table-column>
          <el-table-column fixed prop="Employee_Name" label="Employee Name">
          </el-table-column>
          <el-table-column fixed prop="Employee_Email" label="Employee Email">
          </el-table-column>
          <el-table-column fixed prop="Status" label="Status">
          </el-table-column>
          <el-table-column fixed prop="Access" label="Access Level">
          </el-table-column>
          <el-table-column fixed label="Operations">
            <template slot-scope="scope">
              <el-button
              size="mini"
              type="danger"
              @click="handleDisable(scope.$index, scope.row)"
              >Disable</el-button
              >
              <el-button
                v-if="scope.row.Access === 'Employee'"
                @click="handleAdmin(scope.$index, scope.row)"
                type="primary"
                size="mini"
                >Make Admin
              </el-button>
            </template>
          </el-table-column>
        </el-table-column>
      </el-table>
    </div>
    <p></p>
    <el-table
      :data="disabledEmployee"
      style="width: 100%"
      border
      :default-sort="{prop: 'Employee_ID', order: ''}"
      :header-cell-style="{background: '#ffbfbf'}"
    >
      <el-table-column label="Disabled Employee Accounts">
        <el-table-column fixed prop="Employee_ID" label="Employee ID" sortable>
        </el-table-column>
        <el-table-column fixed prop="Employee_Name" label="Employee Name">
        </el-table-column>
        <el-table-column fixed prop="Employee_Email" label="Employee Email">
        </el-table-column>
        <el-table-column fixed prop="Status" label="Status"> </el-table-column>
        <el-table-column fixed prop="Access" label="Access Level">
        </el-table-column>
        <el-table-column fixed label="Operations">
          <template slot-scope="scope">
            <el-button
            size="mini"
            type="success"
            @click="handleEnable(scope.$index, scope.row)"
            >Enable</el-button
            >
            <el-button
                v-if="scope.row.Access === 'Employee'"
                @click="handleAdmin(scope.$index, scope.row)"
                type="primary"
                size="mini"
                >Make Admin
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
      AllEmployees: [
        {
          Employee_ID: '01423974',
          Employee_Name: 'Employee 1',
          Employee_Contact: '12345678',
          Employee_Email: 'employee1@gmail.com',
          Access: 'Admin',
          Status: 'Active'
        },
        {
          Employee_ID: '01423975',
          Employee_Name: 'Employee 2',
          Employee_Contact: '12345678',
          Employee_Email: 'employee2@gmail.com',
          Access: 'Employee',
          Status: 'Active'
        },
        {
          Employee_ID: '01423976',
          Employee_Name: 'Employee 3',
          Employee_Contact: '12345678',
          Employee_Email: 'employee3@gmail.com',
          Access: 'Employee',
          Status: 'Disabled'
        },
        {
          Employee_ID: '01423977',
          Employee_Name: 'Employee 4',
          Employee_Contact: '12345678',
          Employee_Email: 'employee4@gmail.com',
          Access: 'Admin',
          Status: 'Active'
        },
        {
          Employee_ID: '01423978',
          Employee_Name: 'Employee 5',
          Employee_Contact: '12345678',
          Employee_Email: 'employee5@gmail.com',
          Access: 'Employee',
          Status: 'Active'
        },
        {
          Employee_ID: '01423978',
          Employee_Name: 'Employee 6',
          Employee_Contact: '12345678',
          Employee_Email: 'employee6@gmail.com',
          Access: 'Admin',
          Status: 'Disabled'
        }
      ],
      activeEmployee: [],
      disabledEmployee: []
    }
  },
  methods: {
    handleAdmin(index, row) {
      console.log(index, row)
      this.$confirm('Are you sure you want to make ' + row.Employee_Name + ' an admin?', 'Make Admin', {
        confirmButtonText: 'OK',
        cancelButtonText: 'Cancel',
        type: 'warning'
      }).then(() => {
        this.activeEmployee[index].Access = 'Admin'
        this.$message({
          type: 'success',
          message: row.Employee_Name + ' has been made an admin'
        })
      }).catch(() => {
        this.$message({
          type: 'info',
          message: 'Delete canceled'
        })
      })
    },
    handleDisable(index, row) {
      console.log(index, row)
      this.$confirm('Are you sure disable ' + row.Employee_Name + '\'s account ?', 'Disable', {
        confirmButtonText: 'OK',
        cancelButtonText: 'Cancel',
        type: 'warning'
      }).then(() => {
        this.activeEmployee[index].Status = 'Disabled'
        this.disabledEmployee.push(this.activeEmployee[index])
        this.activeEmployee.splice(index, 1)
        this.$message({
          type: 'success',
          message: row.Employee_Name + '\'s account has been disabled'
        })
      }).catch(() => {
        this.$message({
          type: 'info',
          message: 'Disable canceled'
        })
      })
    },
    handleEnable(index, row) {
      console.log(index, row)
      this.$confirm('Are you sure enable ' + row.Employee_Name + '\'s account?', 'Enable', {
        confirmButtonText: 'OK',
        cancelButtonText: 'Cancel',
        type: 'warning'
      }).then(() => {
        this.$message({
          type: 'success',
          message: row.Employee_Name + '\'s account has been enabled'
        })
      }).catch(() => {
        this.$message({
          type: 'info',
          message: 'Enable canceled'
        })
      })
    },
    sortEmployee() {
      this.activeEmployee = []
      this.disabledEmployee = []
      for (let i = 0; i < this.AllEmployees.length; i++) {
        if (this.AllEmployees[i].Status === 'Active') {
          this.activeEmployee.push(this.AllEmployees[i])
        } else {
          this.disabledEmployee.push(this.AllEmployees[i])
        }
      }
    }
  },
  created() {
    this.sortEmployee()
  }
}

</script>

<style></style>
